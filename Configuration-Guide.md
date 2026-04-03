# Configuration Guide

## Option Struct

The `Option` struct controls how the master server behaves and how worker processes are spawned.

```go
type Option struct {
    Args      []string  // Arguments passed to worker processes
    NumWorker int       // Number of workers (default: 5, must be > 0)
}
```

## Configuration Patterns

### Pattern 1: Defaults (No Configuration)

```go
worker.RunMasterServer(8080, os.Args[0])
```

**Result:**
- 5 workers spawned
- Port 8080
- No additional arguments to workers

### Pattern 2: Custom Worker Count

```go
worker.RunMasterServer(8080, os.Args[0], worker.Option{
    NumWorker: 4,
})
```

**Result:**
- 4 workers spawned
- Port 8080

### Pattern 3: Custom Arguments

```go
worker.RunMasterServer(8080, os.Args[0], worker.Option{
    Args: []string{"-verbose", "-config", "app.yml"},
})
```

**Result:**
- 5 workers spawned (default)
- Port 8080
- Each worker receives: `-verbose -config app.yml`

### Pattern 4: Full Configuration

```go
worker.RunMasterServer(8080, os.Args[0], worker.Option{
    NumWorker: 8,
    Args:      []string{"-verbose", "-timeout", "60s"},
})
```

**Result:**
- 8 workers spawned
- Port 8080
- Each worker receives arguments

## Fluent API

Build options using method chaining:

```go
opt := worker.DefaultOption().
    WithNumWorker(10).
    WithArgs("-verbose", "-debug")

worker.RunMasterServer(8080, os.Args[0], opt)
```

## Common Configurations

### Development (Verbose)

```go
opt := worker.Option{
    NumWorker: 2,  // Fewer workers for dev
    Args:      []string{"-verbose", "-debug"},
}
worker.RunMasterServer(8080, os.Args[0], opt)
```

### Production (CPU-Optimized)

```go
opt := worker.Option{
    NumWorker: runtime.NumCPU(),  // One per core
    Args:      []string{"-config", "/etc/myapp/config.yml"},
}
worker.RunMasterServer(8080, os.Args[0], opt)
```

### Testing (Single Worker)

```go
opt := worker.Option{
    NumWorker: 1,  // Single worker for predictability
    Args:      []string{"-test", "-timeout", "10s"},
}
worker.RunMasterServer(8080, os.Args[0], opt)
```

### High Traffic (Many Workers)

```go
opt := worker.Option{
    NumWorker: runtime.NumCPU() * 2,  // Oversubscription
    Args:      []string{"-pool-size", "100"},
}
worker.RunMasterServer(8080, os.Args[0], opt)
```

## Worker Count Recommendations

| Workload Type | Recommendation | Reasoning |
|---------------|-----------------|-----------|
| **CPU-bound** | `runtime.NumCPU()` | Minimize context switching |
| **I/O-bound** | `runtime.NumCPU() * 2-4` | High concurrency needed |
| **Mixed** | `runtime.NumCPU()` | Conservative default |
| **Development** | 2-4 | Easy to debug, fast startup |
| **Testing** | 1 | Predictable, no race conditions |

## Port Configuration

Specify in the first parameter:

```go
worker.RunMasterServer(
    9000,              // Port number
    os.Args[0],
    worker.Option{},
)
```

**Valid ports:** 1-65535

**Common ports:**
- 80 — HTTP (requires root)
- 8080 — HTTP (non-privileged)
- 443 — HTTPS (requires root)
- 8443 — HTTPS (non-privileged)

## Passing Arguments to Workers

Arguments are provided via the `Args` field:

```go
worker.RunMasterServer(8080, os.Args[0], worker.Option{
    Args: []string{
        "-verbose",
        "-config", "/etc/app/config.yml",
        "-timeout", "60s",
        "-db-host", "db.example.com",
    },
})
```

**In the worker process:**
```go
flag.StringVar(&configPath, "config", "", "Config file path")
flag.StringVar(&dbHost, "db-host", "localhost", "Database host")
flag.BoolVar(&verbose, "verbose", false, "Verbose logging")
flag.DurationVar(&timeout, "timeout", 30*time.Second, "Request timeout")
flag.Parse()
```

## Validation

Validate options before use:

```go
opt := worker.Option{NumWorker: 0}  // Invalid!

if err := opt.Validate(); err != nil {
    log.Fatal(err)  // "NumWorker must be greater than 0"
}
```

Validate multiple options:

```go
opts := []worker.Option{opt1, opt2, opt3}
if err := worker.ValidateOptions(opts...); err != nil {
    log.Fatal(err)
}
```

## Advanced: Custom File Descriptors

For systemd socket activation or custom socket setup:

```go
listener, _ := net.Listen("tcp", ":9000")
file, _ := listener.(*net.TCPListener).File()

worker.RunMasterWith(
    []*os.File{file},
    os.Args[0],
    worker.Option{
        NumWorker: 8,
        Args:      []string{"-mode", "production"},
    },
)
```

## Environment Variables

Environment variables are automatically set by the master:

### WORKER_ID

Automatically set to 1-based worker number:

```go
workerID := os.Getenv("WORKER_ID")
log.Printf("Worker %s starting", workerID)
```

### Passing Custom Environment

Arguments alone can't set environment variables directly, but you can:

```go
// In worker process, check argument for custom env behavior
if slices.Contains(os.Args, "-mode=isolated") {
    os.Setenv("CUSTOM_MODE", "isolated")
}
```

Or add custom logic in the worker executable to parse arguments and set environment accordingly.

## Shutdown Configuration

Master shutdown behavior:

- **Timeout:** 30 seconds (hardcoded in master.go)
- **Sequence:**
  1. Send SIGTERM to all workers
  2. Wait up to 30 seconds
  3. Force kill remaining workers

To customize shutdown timeout, you would need to modify `master.go` and recompile.

## Default Values

| Setting | Default | Minimum | Maximum |
|---------|---------|---------|---------|
| NumWorker | 5 | 1 | System limit |
| Port | (required) | 1 | 65535 |
| Args | [] | N/A | N/A |
| Shutdown Timeout | 30s | N/A | N/A |

## Error Cases

### NumWorker = 0

```go
opt := worker.Option{NumWorker: 0}
err := opt.Validate()
// err: "NumWorker must be greater than 0"
```

### Negative NumWorker

```go
opt := worker.Option{NumWorker: -5}
err := opt.Validate()
// err: "NumWorker must be greater than 0"
```

### Port Out of Range

```go
worker.RunMasterServer(70000, "myapp")  // > 65535
// Fatal: "Invalid port number: 70000"
```

### Empty Command

```go
worker.RunMasterServer(8080, "")  // Empty
// Fatal: "Command cannot be empty"
```

## Next Steps

- **[API Reference](API-Reference)** — Function documentation
- **[Deployment](Deployment)** — systemd integration
- **[Troubleshooting](Troubleshooting)** — Common issues
