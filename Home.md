# Worker Pattern Wiki

Welcome to the **worker-pattern** project! This is a research lab exploring the **master-worker pattern** in Go, deployed under Unix systemd control.

## 📚 Quick Navigation

- **[Getting Started](Getting-Started)** — Installation, build, and first run
- **[Architecture Overview](Architecture-Overview)** — Core concepts and design
- **[Public API Reference](Public-API-Reference)** — Complete function documentation
- **[Configuration Guide](Configuration-Guide)** — Option struct and customization
- **[Deployment Guide](Deployment-Guide)** — systemd integration and production setup
- **[Troubleshooting](Troubleshooting)** — Common issues and solutions

## 🎯 What is Worker Pattern?

This project implements a **socket-sharing pattern** where:

1. **Master process** creates a TCP listener and extracts its file descriptor
2. **Worker processes** receive the FD and reconstruct the listener
3. **All workers** concurrently call `Accept()` on the shared socket
4. **Kernel** fairly distributes connections across available workers

This enables:
- ✅ Efficient load distribution without extra proxies
- ✅ Graceful restarts without dropping connections
- ✅ CPU affinity for each worker (1 worker per core)
- ✅ systemd integration for process management

## 🏗️ Repository Structure

```
lab_WorkerPattern/
├── cmd/
│   └── v1/main.go              # Experimental implementation
├── pkg/worker/
│   ├── master.go               # Master process management
│   ├── worker.go               # Worker process handling
│   ├── spawn.go                # Process spawning
│   ├── notify.go               # systemd notifications
│   └── examples/main.go        # Usage examples
├── README.md                   # Project overview
├── CONTRIBUTING.md             # Developer guide
└── Makefile                    # Build automation
```

**Key distinction:**
- `cmd/v*/main.go` — **Experiments**: research testbeds (structure may change)
- `pkg/worker/` — **Results**: stable, production-ready package API

## 🚀 Quick Start

```bash
# Build
make build

# Run with defaults (5 workers, port 8080)
make run

# Run tests
make test

# Custom worker count
make run numWorkers=4 port=3000
```

## 📖 Core Concepts

### File Descriptor Inheritance
- Master passes socket FD via `os.ExtraFiles`
- Workers access it as FD 3 (stdin=0, stdout=1, stderr=2, extra[0]=3)
- No port bind conflicts — only master binds

### WORKER_ID Convention
- Uses **1-based numbering** (1, 2, 3, ...) for user-friendly logs
- Set automatically by master on each worker process
- Visible in logs and monitoring

### Graceful Shutdown
- Signal handlers in both master and worker processes
- Master waits up to 30 seconds for workers to exit
- Explicit systemd notifications (READY=1, STOPPING=1)
- Force kill if timeout exceeded

## 💡 Example Usage

```go
package main

import "github.com/golang-devkit/worker-pattern/pkg/worker"

func main() {
    if os.Getenv("WORKER_ID") == "" {
        // Master process
        worker.RunMasterServer(8080, os.Args[0], worker.Option{
            NumWorker: 4,
        })
    } else {
        // Worker process
        worker.RegisterWorker(func() {
            // Your HTTP handler or business logic here
        })
    }
}
```

## 🔗 Related Documentation

- [README.md](https://github.com/golang-devkit/worker-pattern) — Project overview
- [CONTRIBUTING.md](https://github.com/golang-devkit/worker-pattern/blob/main/CONTRIBUTING.md) — Developer guidelines
- [Go 1.25.7 Documentation](https://golang.org/doc/) — Language reference

## 📝 License

This project is part of the golang-devkit research initiative.

---

**Last Updated:** 2026-04-03

**Questions?** Open an issue on [GitHub](https://github.com/golang-devkit/worker-pattern/issues)
