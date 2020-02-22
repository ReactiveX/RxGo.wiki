# BufferWithCount Operator

## Overview

BufferWithCount returns an Observable that emits buffers of items it collects from the source Observable.

The resulting Observable emits buffers every skip items, each containing a slice of count items.

When the source Observable completes or encounters an error, the resulting Observable emits the current buffer and propagates the notification from the source Observable.

![](http://reactivex.io/documentation/operators/images/Buffer.png)

## Example

### Without Skip

```go
observable := rxgo.Just([]interface{}{1, 2, 3, 4, 5, 6}).
	BufferWithCount(3, 3)
```

* Output:

```
1 2 3
4 5 6
```

### With Skip

```go
observable := rxgo.Just([]interface{}{1, 2, 3, 4, 5, 6}).
	BufferWithCount(3, 2)
```

* Output:

```
1 2 nil
3 4 nil
5 6 nil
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