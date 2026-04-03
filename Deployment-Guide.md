# Deployment Guide

## Overview

This guide covers deploying worker-pattern applications with systemd, including service setup, socket activation, and monitoring.

## Basic systemd Service File

Create `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Worker Pattern Application
Documentation=https://github.com/golang-devkit/worker-pattern/wiki
After=network.target

[Service]
Type=notify
ExecStart=/usr/local/bin/myapp -port=8080
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal
SyslogIdentifier=myapp

# Performance tuning
CPUAffinity=0-7
LimitNOFILE=65536

# Graceful shutdown
KillMode=mixed
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

### Key Service Settings

- **Type=notify** — Application sends READY=1 and STOPPING=1 signals
- **KillMode=mixed** — Master gets SIGTERM, workers get SIGKILL if needed
- **TimeoutStopSec=30** — Match master's shutdown timeout (30s)
- **Restart=on-failure** — Automatically restart on crash
- **StandardOutput=journal** — Integrate with systemd logging

## Installation Steps

### 1. Build the Application

```bash
make build
cp ./bin/app /usr/local/bin/myapp
chmod +x /usr/local/bin/myapp
```

### 2. Create Service File

```bash
sudo tee /etc/systemd/system/myapp.service > /dev/null << 'EOF'
[Unit]
Description=My Worker Pattern Application
After=network.target

[Service]
Type=notify
ExecStart=/usr/local/bin/myapp
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

### 3. Reload systemd

```bash
sudo systemctl daemon-reload
```

### 4. Start the Service

```bash
sudo systemctl start myapp
```

### 5. Check Status

```bash
sudo systemctl status myapp
```

## Configuration Examples

### Multi-Port Load Balancing

Deploy multiple instances on different ports:

```bash
# /etc/systemd/system/myapp-8080.service
ExecStart=/usr/local/bin/myapp -port=8080 -workers=4

# /etc/systemd/system/myapp-8081.service
ExecStart=/usr/local/bin/myapp -port=8081 -workers=4

# /etc/systemd/system/myapp-8082.service
ExecStart=/usr/local/bin/myapp -port=8082 -workers=4
```

Start all:
```bash
sudo systemctl start myapp-8080 myapp-8081 myapp-8082
```

### Resource Limits

Restrict CPU and memory:

```ini
[Service]
# CPU affinity (cores 0-7)
CPUAffinity=0-7

# Memory limit
MemoryLimit=1G

# File descriptor limit
LimitNOFILE=65536

# Process limit
LimitNPROC=512
```

### Dependent Services

Configure other services to start after worker-pattern:

```ini
# /etc/systemd/system/myproxy.service
[Unit]
Description=My Reverse Proxy
After=myapp.service
Requires=myapp.service

[Service]
ExecStart=/usr/local/bin/myproxy -backend=localhost:8080
```

Start proxy after app:
```bash
sudo systemctl start myapp myproxy
```

## Monitoring

### View Logs

```bash
# Last 100 lines
sudo journalctl -u myapp -n 100

# Follow in real-time
sudo journalctl -u myapp -f

# Since last boot
sudo journalctl -u myapp -b

# JSON format
sudo journalctl -u myapp -o json
```

### Check Status

```bash
sudo systemctl status myapp

# Active status
sudo systemctl is-active myapp

# Running processes
ps aux | grep myapp
```

### Monitor Resource Usage

```bash
# Show resource usage
sudo systemctl show myapp -p CPUUsageNSec,MemoryCurrent

# Continuous monitoring
watch -n 1 'systemctl show myapp -p MemoryCurrent,CPUUsageNSec'
```

## Graceful Restart

systemd ensures graceful restarts:

```bash
# Restart (causes brief downtime)
sudo systemctl restart myapp

# Reload (if your app supports it)
sudo systemctl reload myapp

# Restart without killing workers immediately
sudo systemctl restart myapp --kill-who=main
```

**What happens:**
1. systemd sends SIGTERM to master
2. Master notifies: STOPPING=1
3. Master sends SIGTERM to all workers
4. Workers gracefully shut down (finish in-flight requests)
5. Master waits up to 30 seconds
6. systemd restarts the service

## Enabling at Boot

```bash
sudo systemctl enable myapp
sudo systemctl status myapp --no-pager

# Verify it's enabled
systemctl is-enabled myapp  # Output: enabled
```

## High Availability Setup

### Multiple Machines with Load Balancer

```
┌─────────────────┐
│ Load Balancer   │
│ (nginx/haproxy) │
└────────┬────────┘
         │
    ┌────┴────┬─────────┬─────────┐
    │          │         │         │
┌───▼─┐   ┌───▼─┐   ┌───▼─┐   ┌───▼─┐
│App1 │   │App2 │   │App3 │   │App4 │
│:808 │   │:808 │   │:808 │   │:808 │
│ 0   │   │ 1   │   │ 2   │   │ 3   │
└─────┘   └─────┘   └─────┘   └─────┘
(workers=8)
```

Configure nginx upstream:

```nginx
upstream workers {
    server localhost:8080;
    server localhost:8081;
    server localhost:8082;
    server localhost:8083;
}

server {
    listen 80;
    location / {
        proxy_pass http://workers;
    }
}
```

## Automated Deployment

### Systemd Timer for Restarts

Create `/etc/systemd/system/myapp-restart.timer`:

```ini
[Unit]
Description=Restart myapp daily
Requires=myapp-restart.service

[Timer]
OnCalendar=daily
OnCalendar=*-*-* 02:00:00

[Install]
WantedBy=timers.target
```

Create `/etc/systemd/system/myapp-restart.service`:

```ini
[Unit]
Description=Restart myapp service
After=network.target

[Service]
Type=oneshot
ExecStart=/bin/systemctl restart myapp
```

Enable:
```bash
sudo systemctl enable myapp-restart.timer
sudo systemctl start myapp-restart.timer
```

## Troubleshooting Deployment

### Service Won't Start

Check logs:
```bash
sudo journalctl -u myapp -n 20

# Check systemd diagnostics
sudo systemctl status myapp -l

# Check service file syntax
sudo systemd-analyze verify myapp.service
```

### Workers Not Starting

Check master logs for spawn errors:
```bash
sudo journalctl -u myapp -p err
```

Look for:
- Command not found
- Permission denied
- File descriptor issues

### High Memory Usage

Monitor per-worker memory:
```bash
ps aux | grep myapp | head -10
```

Reduce worker count or optimize per-worker memory usage.

### Port Already in Use

```bash
# Find what's using the port
sudo lsof -i :8080

# Kill if necessary
sudo kill -9 <PID>

# Then restart service
sudo systemctl restart myapp
```

## Health Checks

### HTTP Health Endpoint

Add to your worker application:

```go
worker.RegisterWorker(func() {
    http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(map[string]string{
            "status": "ok",
            "worker": os.Getenv("WORKER_ID"),
        })
    })
    
    // ... rest of your handler
})
```

Monitor health:
```bash
curl http://localhost:8080/health
```

### systemd Health Check

Use `ExecHealthCheck` (systemd 250+):

```ini
[Service]
ExecHealthCheck=/usr/bin/curl -f http://localhost:8080/health
```

## Next Steps

- **[Troubleshooting](Troubleshooting)** — Common issues and solutions
- **[Architecture](Architecture-Overview)** — Understanding the design
- **[Configuration](Configuration)** — Advanced configuration options
