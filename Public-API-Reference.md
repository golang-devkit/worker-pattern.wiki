# API Reference

## Overview

The `pkg/worker` package provides a clean, extensible API for implementing the master-worker pattern in Go.

## Configuration Structure

### Option

Controls master server behavior and worker processes.

```go
type Option struct {
    Args      []string  // Arguments passed to worker processes
    NumWorker int       // Number of workers (default: 5, must be > 0)
}
```

#### Fields

- **Args** — Command-line arguments forwarded to each worker process
  - Default: `[]` (empty)
  - Example: `[]string{"-verbose", "-timeout", "60s"}`

- **NumWorker** — Number of worker processes to spawn
  - Default: `5`
  - Must be greater than 0
  - Typically set to `runtime.NumCPU()` for CPU-bound workloads

#### Methods

**WithArgs(args ...string) Option**
```go
opt := worker.DefaultOption().WithArgs("-verbose", "-debug")
// Returns Option with Args set
```

**WithNumWorker(n int) Option**
```go
opt := worker.DefaultOption().WithNumWorker(8)
// Returns Option with NumWorker set
```

**Validate() error**
```go
err := opt.Validate()
if err != nil {
    log.Fatal(err)  // "NumWorker must be greater than 0"
}
```

**DefaultOption() Option**
```go
opt := worker.DefaultOption()
// Returns Option{Args: [], NumWorker: 5}
```

**ValidateOptions(opts ...Option) error**
```go
err := worker.ValidateOptions(opt1, opt2, opt3)
if err != nil {
    log.Fatal(err)  // Validation error with option index
}
```

## Main Functions

### RunMasterServer

Starts the master server on a specified port, creating a shared socket and spawning worker processes.

```go
func RunMasterServer(port int, command string, opts ...Option)
```

#### Parameters

- **port** — TCP port to listen on (1-65535)
- **command** — Path to executable for worker processes
- **opts** — Optional configuration (variadic)

#### Behavior

1. Validates port and command
2. Creates TCP listener on specified port
3. Extracts listener file descriptor
4. Delegates to `RunMasterWith()` with configuration

#### Returns

- None (blocks until shutdown signal received)

#### Example

**Default configuration:**
```go
worker.RunMasterServer(8080, os.Args[0])
// Spawns 5 workers with no additional arguments
```

**Custom worker count:**
```go
worker.RunMasterServer(8080, os.Args[0], worker.Option{NumWorker: 4})
// Spawns 4 workers
```

**Full configuration:**
```go
worker.RunMasterServer(8080, os.Args[0], worker.Option{
    NumWorker: 8,
    Args:      []string{"-verbose", "-config", "app.yml"},
})
// Spawns 8 workers with arguments
```

#### Errors

- **Invalid port** → Fatal error: "Invalid port number"
- **Empty command** → Fatal error: "Command cannot be empty"
- **Cannot bind port** → Fatal error: `net.Listen()` error
- **Cannot extract FD** → Fatal error: File() error

---

### RunMasterWith

Advanced version: starts the master server using custom file descriptors (e.g., inherited from systemd socket activation).

```go
func RunMasterWith(extraFiles []*os.File, command string, opts ...Option)
```

#### Parameters

- **extraFiles** — File descriptors to pass to workers (e.g., socket)
- **command** — Path to executable for worker processes
- **opts** — Optional configuration (variadic)

#### Behavior

1. Validates inputs
2. Merges all provided options (uses max NumWorker, appends all Args)
3. Spawns workers with provided file descriptors
4. Handles graceful shutdown

#### Example

**With inherited socket:**
```go
listener, _ := net.Listen("tcp", ":9000")
file, _ := listener.(*net.TCPListener).File()

worker.RunMasterWith([]*os.File{file}, "myapp", worker.Option{
    NumWorker: 10,
})
```

**With systemd socket activation:**
```go
// systemd passes inherited FDs; access via ExtraFiles[0]
worker.RunMasterWith([]*os.File{os.NewFile(3, "socket")}, cmd, opts...)
```

---

### RegisterWorker

Registers the current process as a worker, executing the provided callback function.

```go
func RegisterWorker(executeFunc func()) error
```

#### Parameters

- **executeFunc** — Function to execute in worker process

#### Behavior

1. Reconstructs listener from inherited file descriptor (FD 3)
2. Pins worker to single CPU core (`runtime.GOMAXPROCS(1)`)
3. Calls provided function
4. Handles graceful shutdown

#### Example

**HTTP server:**
```go
worker.RegisterWorker(func() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello from Worker %s\n", os.Getenv("WORKER_ID"))
    })
    
    listener, _ := net.FileListener(os.NewFile(3, "listener"))
    http.Serve(listener, nil)
})
```

**With middleware:**
```go
worker.RegisterWorker(func() {
    router := http.NewServeMux()
    router.HandleFunc("/", homeHandler)
    router.HandleFunc("/api/data", apiHandler)
    
    listener, _ := net.FileListener(os.NewFile(3, "listener"))
    server := &http.Server{Handler: router}
    server.Serve(listener)
})
```

---

## Environment Variables

### WORKER_ID

Set by master on each worker process.

- **Format**: 1-based integer (1, 2, 3, ...)
- **Purpose**: Worker identification in logs and monitoring
- **Example**: `"1"`, `"2"`, `"5"`

```go
workerID := os.Getenv("WORKER_ID")
if workerID != "" {
    log.Printf("Running as Worker %s", workerID)
}
```

### NOTIFY_SOCKET

Automatically set by systemd when the service is socket-activated.

- **Format**: Path to systemd notification socket
- **Example**: `"/run/systemd/notify"`
- **Purpose**: Enables `sdNotify()` to communicate with systemd

## Signal Handling

### Signals in Master

- **SIGTERM** — Graceful shutdown (from systemd or user)
- **SIGINT** — Graceful shutdown (Ctrl+C)

Master waits up to 30 seconds for workers to exit, then force kills if needed.

### Signals in Worker

- **SIGTERM** — Graceful shutdown
  - Close listening socket
  - Finish in-flight requests
  - Exit

## Backward Compatibility

All API changes maintain backward compatibility:

```go
// Old code still works
worker.RunMasterServer(8080, os.Args[0])

// New code with options
worker.RunMasterServer(8080, os.Args[0], worker.Option{NumWorker: 4})
```

## Error Handling

### Validation Errors

```go
if err := worker.ValidateOptions(opt); err != nil {
    log.Printf("Invalid option: %v", err)
}
```

### File Descriptor Errors

Logged but non-fatal in most cases:
```
Warning: failed to signal worker 2 (PID 12346): operation not permitted
```

## See Also

- **[Configuration Guide](Configuration)** — Detailed configuration options
- **[Architecture Overview](Architecture-Overview)** — How it all works
- **[Examples](https://github.com/golang-devkit/worker-pattern/tree/main/pkg/worker/examples)** — Working code samples
