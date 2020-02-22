# Options

## WithBufferedChannel

Configure the capacity of the output channel.

```go
rxgo.WithContext(1)
```

## WithContext

Allows passing a context. The Observable will listen to its done signal to close itself.

```go
rxgo.WithContext(ctx)
```