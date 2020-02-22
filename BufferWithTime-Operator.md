# BufferWithTime Operator

## Overview

BufferWithTime returns an Observable that emits buffers of items it collects from the source Observable. 

The resulting Observable starts a new buffer periodically, as determined by the
timeshift argument. It emits each buffer after a fixed timespan, specified by the timespan argument.

When the source Observable completes or encounters an error, the resulting Observable emits the current buffer and propagates the notification from the source Observable.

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
	BufferWithTime(rxgo.WithDuration(3*time.Second), nil)
```

* Output:

```
0 1 2
3 4 5
6 7 8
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