# Architecture Overview

## Core Design Principle

The **worker-pattern** implements a socket-sharing mechanism where multiple worker processes share a single TCP listener, enabling:

- Efficient load distribution without a reverse proxy
- Graceful restarts without connection loss
- Per-worker CPU affinity for optimal performance
- systemd integration for process lifecycle management

## Process Architecture

### Master Process Flow

```
┌─────────────────────────────────────────────────────────┐
│ Master Process                                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ 1. Create TCP Listener                                  │
│    listener, err := net.Listen("tcp", ":8080")         │
│                                                         │
│ 2. Extract File Descriptor                              │
│    file, _ := listener.(*net.TCPListener).File()       │
│                                                         │
│ 3. Spawn N Worker Processes                             │
│    ├─ Worker 1 (PID: 12345) ─────┐                    │
│    ├─ Worker 2 (PID: 12346) ─────┤                    │
│    ├─ Worker 3 (PID: 12347) ─────┼─ Shared FD 3       │
│    ├─ Worker 4 (PID: 12348) ─────┤                    │
│    └─ Worker 5 (PID: 12349) ─────┘                    │
│                                                         │
│ 4. Notify systemd: READY=1                              │
│    (Dependent services can now start)                   │
│                                                         │
│ 5. Wait for Signals (SIGINT/SIGTERM)                    │
│                                                         │
│ 6. Graceful Shutdown                                    │
│    ├─ Notify systemd: STOPPING=1                       │
│    ├─ Send SIGTERM to all workers                      │
│    ├─ Wait max 30 seconds                              │
│    ├─ Force kill if timeout exceeded                   │
│    └─ Exit                                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Worker Process Flow

```
┌─────────────────────────────────────────────────────────┐
│ Worker Process (N instances)                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ 1. Receive File Descriptor                              │
│    fd := os.NewFile(uintptr(3), "listener")            │
│                                                         │
│ 2. Reconstruct Listener                                 │
│    listener := net.FileListener(fd)                    │
│                                                         │
│ 3. Pin to Single CPU Core                               │
│    runtime.GOMAXPROCS(1)                               │
│                                                         │
│ 4. Accept Connections                                   │
│    conn, _ := listener.Accept()  ─┐                   │
│    (Kernel distributes fairly) ──┼─→ HTTP Handler    │
│                                   │                    │
│ 5. Handle Shutdown Signal                               │
│    ├─ Receive SIGTERM from master                      │
│    ├─ Close listening socket                           │
│    ├─ Finish in-flight requests                        │
│    └─ Exit                                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## File Descriptor Inheritance

**Why file descriptors?**

Traditional approach (doesn't work):
- Worker 1 binds to port 8080 ✓
- Worker 2 tries to bind to port 8080 ✗ (Address already in use)

**Socket sharing solution:**

1. Master binds once and extracts the FD (file descriptor)
2. Master passes FD 3 to each worker via `os.ExtraFiles`
3. Workers reconstruct the listener from FD 3
4. All workers share the same socket — kernel distributes connections

```
File Descriptor Table:
┌────────────────────────────────────┐
│ FD 0: stdin (inherited)            │
│ FD 1: stdout (inherited)           │
│ FD 2: stderr (inherited)           │
│ FD 3: listener socket (from master)│ ← ExtraFiles[0]
└────────────────────────────────────┘
```

## Concurrency Model

### Connection Acceptance (Kernel Fair Distribution)

```
                         ┌─────────────────────┐
                         │  Kernel Listen Queue│
                         │  (Fair distribution)│
                         └──────────────┬──────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    │                   │                   │
            ┌───────▼────────┐  ┌──────▼────────┐  ┌──────▼────────┐
            │ Worker 1       │  │ Worker 2      │  │ Worker 3      │
            │ Accept() ────► │  │ Accept() ───► │  │ Accept() ──► │
            │ Ready          │  │ Handling Req  │  │ Ready         │
            └────────────────┘  └───────────────┘  └───────────────┘

The kernel automatically distributes incoming connections to the next
available worker, ensuring fair load distribution without additional
coordination.
```

## Signal Handling & Graceful Shutdown

### Master Signal Handler

```
SIGTERM/SIGINT (from systemd or user)
        │
        ▼
Send STOPPING=1 to systemd
        │
        ▼
Send SIGTERM to all workers
        │
        ▼
Wait up to 30 seconds
        │
        ├─ All workers exit ────▶ Exit gracefully
        │
        └─ Timeout ────────────▶ Force kill remaining workers → Exit
```

### Worker Signal Handler

```
SIGTERM (from master)
        │
        ▼
listener.Close()  (stops accepting new connections)
        │
        ▼
Wait for in-flight requests to complete
        │
        ▼
Exit gracefully
```

## systemd Integration

### Ready Notification

When the master has spawned all workers and is ready to accept connections:
```
sdNotify("READY=1")
```

This tells systemd that:
- The service is fully operational
- Dependent services (After=worker-pattern) can now start
- The service startup did not timeout

### Stopping Notification

When the master receives a shutdown signal:
```
sdNotify("STOPPING=1")
```

This tells systemd that:
- The service is shutting down
- Dependent services should start their own shutdown sequence
- The master is in graceful shutdown mode

## Performance Characteristics

### Advantages

1. **No Proxy Overhead** — Direct kernel connection distribution
2. **Per-Worker CPU Pinning** — Each worker → 1 CPU core
3. **Fair Load Distribution** — Kernel ensures fairness
4. **Memory Efficiency** — N workers × baseline memory
5. **Graceful Restarts** — No connection drops during reload

### Considerations

1. **Worker Count** — Typically NumCPU for CPU-bound workloads
2. **Memory per Worker** — Each worker maintains its own state
3. **Shutdown Timeout** — Default 30s may need tuning for long requests
4. **FD Limit** — System must support N+1 listeners (minimal cost)

## Execution Lifecycle

```
1. Binary starts as master (WORKER_ID not set)
   │
2. Master creates TCP listener on port
   │
3. Master spawns N worker processes
   ├─ Set WORKER_ID=1 in env
   ├─ Set WORKER_ID=2 in env
   ├─ ... (for all N workers)
   └─ Pass listener FD via ExtraFiles
   │
4. Each worker:
   ├─ Checks WORKER_ID (set → run as worker)
   ├─ Reconstructs listener from FD 3
   ├─ Pins to 1 CPU core
   └─ Starts accepting connections
   │
5. Master:
   ├─ Waits 500ms for workers to start
   ├─ Notifies systemd READY=1
   ├─ Waits for SIGTERM/SIGINT
   │
6. On shutdown signal:
   ├─ Master notifies systemd STOPPING=1
   ├─ Master sends SIGTERM to all workers
   ├─ Master waits up to 30s for workers to exit
   ├─ If timeout: master force kills remaining workers
   │
7. All processes exit
   └─ systemd may restart (if configured)
```

## Next Steps

- **[Configuration](Configuration)** — Learn configuration options
- **[API Reference](API-Reference)** — Explore the public API
- **[Deployment](Deployment)** — Set up with systemd
