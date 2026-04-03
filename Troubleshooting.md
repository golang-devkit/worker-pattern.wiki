# Troubleshooting

## Common Issues and Solutions

### Application Won't Start

#### Error: "Command cannot be empty"

**Problem:** `RunMasterServer()` called with empty command string.

**Solution:**
```go
// ❌ Wrong
worker.RunMasterServer(8080, "")

// ✅ Correct
worker.RunMasterServer(8080, os.Args[0])
// or
worker.RunMasterServer(8080, "/path/to/executable")
```

#### Error: "Invalid port number"

**Problem:** Port is out of range (not 1-65535) or zero.

**Solution:**
```go
// ❌ Wrong
worker.RunMasterServer(0, "myapp")      // Port 0
worker.RunMasterServer(70000, "myapp")  // Port > 65535

// ✅ Correct
worker.RunMasterServer(8080, "myapp")
worker.RunMasterServer(443, "myapp")
```

#### Error: "Address already in use"

**Problem:** Port is already bound by another process.

**Solution:**
```bash
# Find what's using the port
lsof -i :8080

# Kill the process
kill -9 <PID>

# Or use a different port
make run port=9000
```

### Workers Not Starting

#### No worker processes appear in ps aux

**Problem:** Workers fail to spawn silently.

**Solution:**
1. Check master logs:
   ```bash
   make run 2>&1 | head -20
   ```

2. Look for error messages like:
   ```
   Failed to start worker 0: exec: "nonexistent": executable file not found
   ```

3. Verify the command path exists and is executable:
   ```bash
   ls -la /path/to/executable
   ./bin/app --help  # Check if it runs
   ```

#### Error: "Too many open files"

**Problem:** System file descriptor limit reached.

**Solution:**
```bash
# Check current limits
ulimit -n

# Increase FD limit for current session
ulimit -n 65536

# Make permanent in /etc/security/limits.conf
echo "* soft nofile 65536" | sudo tee -a /etc/security/limits.conf
echo "* hard nofile 65536" | sudo tee -a /etc/security/limits.conf

# Apply changes
sudo sysctl -p
```

### Graceful Shutdown Issues

#### Shutdown Takes Too Long

**Problem:** Master waits 30 seconds before force-killing workers.

**Symptoms:**
```
Master received shutdown signal
Master stopping workers...
[30-second wait]
All workers stopped gracefully
```

**Solution:**
Check if workers are finishing long-running requests:

```bash
# Monitor worker activity while shutting down
watch -n 1 'ps aux | grep myapp'

# Send shutdown signal
kill <MASTER_PID>
```

If workers don't finish in 30s, they need to:
1. Cancel long-running operations
2. Close database connections
3. Save state

Example in worker:
```go
worker.RegisterWorker(func() {
    ctx, cancel := context.WithCancel(context.Background())
    
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGTERM)
    
    go func() {
        <-sigChan
        cancel()  // Cancel context on SIGTERM
    }()
    
    // Use ctx in your operations
    result := expensiveOperation(ctx)
})
```

#### Workers Killed Immediately

**Problem:** Workers don't have time to shut down gracefully.

**Solution:**
- Increase `TimeoutStopSec` in systemd service file
- Reduce shutdown-critical work
- Implement faster shutdown logic

```ini
[Service]
TimeoutStopSec=60  # Increase from 30s
KillMode=mixed     # Ensure mixed kill mode
```

### High Memory Usage

#### One Worker Consuming Excessive Memory

**Problem:** A single worker process uses 1GB+ while others use 100MB.

**Solutions:**
1. **Check for memory leaks:**
   ```bash
   # Monitor memory growth
   watch -n 1 'ps aux | grep myapp'
   ```

2. **Restart workers periodically:**
   ```bash
   # systemd timer to restart service
   sudo systemctl restart myapp
   ```

3. **Reduce connection pool size:**
   In your worker config, reduce database/connection pools.

4. **Profile memory usage:**
   ```go
   import _ "net/http/pprof"
   
   worker.RegisterWorker(func() {
       go func() {
           http.ListenAndServe("localhost:6060", nil)
       }()
       // ... rest of handler
   })
   ```
   
   Then visit: `http://localhost:6060/debug/pprof/heap`

#### All Workers Consuming Memory Over Time

**Problem:** Memory usage climbs gradually.

**Solution:**
Implement graceful restarts:

```bash
# Restart service daily at 2 AM
sudo systemctl edit myapp-restart.timer
```

Or manually:
```bash
# Gracefully restart
sudo systemctl restart myapp

# Systemd ensures workers finish requests before restarting
```

### CPU Issues

#### Workers Not Scaling Across Cores

**Problem:** All workers run on 1 core, others idle.

**Solution:**
- Master calls `runtime.GOMAXPROCS(1)` per worker (correct by design)
- Verify workers are actually pinned:
  ```bash
  # Check CPU affinity
  taskset -pc <PID>
  ```

#### Worker Consuming 100% CPU

**Problem:** Worker process maxes out one core.

**Solutions:**
1. **Check for infinite loops:**
   ```bash
   # Get stack trace
   sudo gdb -p <PID> -batch -ex "bt" 2>/dev/null
   ```

2. **Use CPU profiling:**
   ```go
   import _ "net/http/pprof"
   
   worker.RegisterWorker(func() {
       go func() {
           http.ListenAndServe("localhost:6060", nil)
       }()
   })
   ```
   
   Then: `go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30`

3. **Increase worker count** to distribute load:
   ```go
   worker.RunMasterServer(8080, os.Args[0], worker.Option{
       NumWorker: runtime.NumCPU() * 2,
   })
   ```

### systemd Integration Issues

#### Service doesn't notify systemd (READY=1)

**Problem:** systemd timeout waiting for READY.

**Solution:**
Check for errors:
```bash
sudo journalctl -u myapp -n 50 | grep -i "notify\|ready\|systemd"
```

Ensure `Type=notify` in service file:
```ini
[Service]
Type=notify
```

#### Service won't restart after crash

**Problem:** Service crashes and stays down.

**Solution:**
Add restart policy to service file:
```ini
[Service]
Restart=on-failure
RestartSec=5

# Restart up to 3 times in 60 seconds
StartLimitInterval=60
StartLimitBurst=3
```

### Logging Issues

#### No logs appearing in journalctl

**Problem:** Can't see application output.

**Solution:**
Ensure logs go to stdout/stderr:
```ini
[Service]
StandardOutput=journal
StandardError=journal
```

Check logs:
```bash
sudo journalctl -u myapp -f
```

#### Logs too verbose or not verbose enough

**Solution:**
Pass `-verbose` flag to workers:
```go
worker.RunMasterServer(8080, os.Args[0], worker.Option{
    Args: []string{"-verbose"},
})
```

Or control via environment:
```bash
# In shell
export LOG_LEVEL=debug
make run
```

### File Descriptor Issues

#### Workers can't listen on inherited socket

**Problem:** Worker fails with "bad file descriptor".

**Solution:**
Verify file descriptor inheritance:
```go
// In worker
fd := os.NewFile(3, "listener")  // FD 3 is from ExtraFiles[0]
if fd == nil {
    log.Fatal("Failed to get inherited FD 3")
}

listener, err := net.FileListener(fd)
if err != nil {
    log.Fatalf("Failed to reconstruct listener: %v", err)
}
```

### Connection Issues

#### Connections not reaching workers

**Problem:** curl or clients can't connect.

**Solution:**
1. **Check if service is listening:**
   ```bash
   sudo netstat -tlnp | grep 8080
   ```

2. **Check firewall:**
   ```bash
   sudo firewall-cmd --add-port=8080/tcp
   # or
   sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
   ```

3. **Check from localhost:**
   ```bash
   curl http://localhost:8080/
   ```

4. **Check from another host:**
   ```bash
   curl http://SERVER_IP:8080/
   ```

### Getting Help

#### Enable debug logging

Add to your application:
```go
// In master or worker
log.SetFlags(log.LstdFlags | log.Lshortfile)
log.Printf("DEBUG: [Function name] message: %v", value)
```

#### Collect diagnostics

```bash
# Service status
systemctl status myapp -l

# Recent logs
journalctl -u myapp -n 100

# Service file
systemctl cat myapp

# Verify service file
systemd-analyze verify myapp.service

# Check resource usage
systemctl show myapp
```

#### Report an issue

When reporting issues, include:
1. Service file content
2. Last 50 lines of logs: `journalctl -u myapp -n 50`
3. Go version: `go version`
4. Relevant configuration (NumWorker, port, etc.)
5. System info: `uname -a`

## Next Steps

- **[Deployment](Deployment)** — systemd setup guide
- **[Configuration](Configuration)** — Configuration options
- **[Architecture](Architecture-Overview)** — Understand the design
