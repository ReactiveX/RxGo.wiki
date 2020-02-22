# BufferWithTimeOrCount Operator

## Overview

BufferWithTimeOrCount returns an Observable that emits buffers of items it collects from the source Observable either from a given count or at a given time interval.

## Example

```go
// Create the producer
ch := make(chan rxgo.Item, 1)
go func() {
	i := 0
	for range time.Tick(time.Second) {
		ch <- rxgo.Of(i)
		i++
	}
}()

observable := rxgo.FromChannel(ch).
	BufferWithTimeOrCount(rxgo.WithDuration(3*time.Second), 2)
```

* Output:

```
0 1
2 3
4 5
...
```

## Options

### WithBufferedChannel

https://github.com/ReactiveX/RxGo/wiki/Options#withbufferedchannel

### WithContext

https://github.com/ReactiveX/RxGo/wiki/Options#withcontext

### WithObservationStrategy

https://github.com/ReactiveX/RxGo/wiki/Options#withobservationstrategy

### WithErrorStrategy

https://github.com/ReactiveX/RxGo/wiki/Options#witherrorstrategy