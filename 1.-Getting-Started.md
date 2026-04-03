# Getting Started

## Prerequisites

- **Go**: 1.25.7 or later
- **Unix/Linux**: systemd support required
- **Git**: For cloning the repository

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/golang-devkit/worker-pattern.git
cd worker-pattern
```

### 2. Build the Application

```bash
make build
# Output: ./bin/app
```

### 3. Run the Application

**With default settings (5 workers, port 8080):**
```bash
make run
```

**With custom configuration:**
```bash
make run numWorkers=4 port=3000
```

## First Run

When you run the application:

1. **Master process** starts and creates a TCP listener on the specified port
2. **Worker processes** are spawned (default: 5)
3. Each worker receives the inherited file descriptor
4. Application is ready to accept connections

**Expected output:**
```
2026/04/03 08:37:12 Listening on port 8080
2026/04/03 08:37:12 Worker 1 started with PID 12345
2026/04/03 08:37:12 Worker 2 started with PID 12346
2026/04/03 08:37:12 Worker 3 started with PID 12347
2026/04/03 08:37:12 Worker 4 started with PID 12348
2026/04/03 08:37:12 Worker 5 started with PID 12349
2026/04/03 08:37:12.500 Notified systemd: READY
```

## Testing

```bash
# Run all tests with race detector
make test

# Clean build artifacts
make clean
```

## Build Variants

### Standard Build
```bash
make build
# Output: ./bin/app (for current OS)
```

### Linux Deployment Build
```bash
make build-linux
# Output: ./bin/app_linux_amd64 (for Linux x86-64)
```

## Next Steps

- **[Architecture Overview](Architecture-Overview)** — Understand how it works
- **[API Reference](API-Reference)** — Learn the public API
- **[Configuration](Configuration)** — Customize behavior
- **[Deployment](Deployment)** — Set up with systemd
