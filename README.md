
# NetChan — Network Channels for Go

[![Go Reference](https://pkg.go.dev/badge/github.com/matveynator/netchan/v2.svg)](https://pkg.go.dev/github.com/matveynator/netchan/v2)

**Bring Go's channel-based concurrency model beyond a single computer.**

## The idea

When two distributed processes need to synchronize, they do not necessarily need a third system: a shared database, Redis, a distributed lock service, or a separate store of shared state.

Imagine an apple. Either I have it, or you have it. If I give it to you, I no longer have it. We do not need a third party to maintain a record of who owns the apple.

**The transfer itself is the change of state.**

NetChan is built around this idea. Instead of storing information about who has permission to proceed, processes can pass that permission directly through a channel.

```mermaid
flowchart LR
    A[Process A] <--> R[(Redis / Shared state)]
    B[Process B] <--> R
```

With NetChan, when the application permits it, the two processes can communicate directly:

```mermaid
flowchart LR
    A[Process A] -->|Transfer ownership| B[Process B]
```

In software, copying state is easy. Keeping those copies consistent is often much harder. Rather than synchronizing separate representations of ownership, we can design applications around the transfer of ownership itself.

A message need not merely describe a state change. Its transfer can be the state change.

Synchronization then becomes a property of communication rather than a separate coordination layer.

## From CPU cores to computers

Go already provides a convenient model for parallel computation: divide a large job into independent sequential tasks, run them as goroutines, and coordinate them through channels.

```go
func processRange(start, end int, done chan<- struct{}) {
    for i := start; i < end; i++ {
        check(i)
    }
    done <- struct{}{}
}

func processAll() {
    done := make(chan struct{})

    go processRange(0,       250_000, done)
    go processRange(250_000, 500_000, done)
    go processRange(500_000, 750_000, done)
    go processRange(750_000, 1_000_000, done)

    for i := 0; i < 4; i++ {
        <-done
    }
}
```

The Go runtime can execute these independent tasks in parallel across available CPU cores. But native Go channels cannot directly cross process or machine boundaries.

NetChan extends the channel model across the network:

```mermaid
flowchart TD
    J[Large job] --> D[Independent tasks]
    D -->|Local channels| A[Computer A: local workers]
    D -->|NetChan| B[Computer B: remote
