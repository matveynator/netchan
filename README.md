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
    D -->|NetChan| B[Computer B: remote workers]
    D -->|NetChan| C[Computer C: remote workers]
```

NetChan does not move goroutines between computers, automatically parallelize sequential code, or act as a distributed scheduler. The application still divides the work and decides how to execute it. NetChan provides the communication mechanism that lets independently running processes participate in the same model.

## Channels inside channels

NetChan can transfer typed Go values and directional channels embedded within those values.

For example, a task can carry both a control channel and a result channel:

```go
type Task struct {
    Work    Work
    Request <-chan Request
    Reply   chan<- Reply
}
```

```mermaid
flowchart LR
    A[Task owner] -->|Work| B[Worker]
    A -->|Request: control / cancellation| B
    B -->|Reply: progress / results| A
```

The worker receives the task and executes ordinary sequential Go code. While it runs, the task owner can send commands, change parameters, or request cancellation. The worker can report progress, errors, or results.

These channels can be used with ordinary Go syntax, including `select`, `range`, and `close` where appropriate.

The `Task` structure is only an example. NetChan does not impose a task model, a request/reply protocol, or a specific channel lifetime. Nested channels may represent subscriptions, event streams, long-lived sessions, or any other application-defined communication pattern.

## Distributed computation

An application can use NetChan to build a distributed worker pool. Idle workers wait for tasks and return to the pool after completing them.

The workers do not need identical hardware. A pool can include laptops, servers, ARM computers, virtual machines, or specialized accelerators. Faster workers can naturally consume more tasks than slower ones.

Several scheduling strategies are possible:

- **Decomposition:** split a large computation into independent tasks.
- **Competitive execution:** run copies of a task on several workers, accept the first valid result, and cancel the remaining copies.
- **Adaptive scheduling:** choose task sizes or workers based on measured performance.

These strategies belong to the application, not to NetChan itself.

## How NetChan works

NetChan v2 exposes real Go channels for communication across a TCP/TLS connection:

```go
connection.Send <- message
message = <-connection.Receive
```

An ordinary send completes when the local NetChan mechanism accepts the value. To wait until the remote application actually reads it, use `Deliver`:

```go
if err := connection.Deliver(message); err != nil {
    // Handle the delivery error.
}
```

A successful `Deliver` confirms that the value was read, not that the remote application has finished processing it.

NetChan v2 provides:

- Typed messages and directional nested channels.
- Message ordering and bounded queues with backpressure.
- Automatic reconnection after temporary network failures.
- Replay of unacknowledged messages and duplicate suppression within a live logical session.
- Explicit acknowledgement of remote application reads.
- Encrypted connections using TLS.

## Why “quantum” network channels?

The word *quantum* is a metaphor for the transfer of logical ownership, not a reference to quantum computing or quantum physics.

The network necessarily creates a temporary encoded copy of the value. NetChan retains it until the corresponding protocol acknowledgements allow it to be released.

```mermaid
flowchart TD
    A[DATA: transfer value] --> B[PREPARED: register on remote side]
    B --> C[DELIVERED: remote application reads value]
    C --> D[RELEASE: release temporary transfer state]
```

After sending mutable data, the sender must stop modifying it. This is an ownership convention followed by the application, not a restriction enforced by the Go type system.

NetChan makes the limits of distributed communication explicit: separate machines cannot perform a single atomic cross-machine `select`, and exactly-once delivery across complete process restarts requires persistent application-level state. A remote read acknowledgement also does not guarantee exactly-once execution of a task.

## Installation

```sh
go get github.com/matveynator/netchan/v2@latest
```

```go
import "github.com/matveynator/netchan/v2"
```

Both endpoints must use protocol v2 and matching message schemas. `Listen` and `Dial` require TLS configuration.

For API details and complete examples, see the [Go reference](https://pkg.go.dev/github.com/matveynator/netchan/v2).

## Where to use it

NetChan can support distributed rendering, scientific simulations, large searches, video processing, compression, distributed builds, crawling, indexing, testing, fuzzing, independent AI inference jobs, and many other channel-oriented applications.

## In essence

Do not create shared state where ownership can be transferred directly.

Do not synchronize copies of ownership where a single logical right is sufficient.

Do not merely communicate that the state has changed. Let communication itself be the state transition.

**NetChan brings Go's channel-oriented programming model across process and machine boundaries.**

## License

[BSD 3-Clause License](LICENSE).
