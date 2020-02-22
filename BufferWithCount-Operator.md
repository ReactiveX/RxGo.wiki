# BufferWithCount Operator

## Overview

BufferWithCount returns an Observable that emits buffers of items it collects from the source Observable.

![](http://reactivex.io/documentation/operators/images/Buffer.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, 3, 4}).
	BufferWithCount(3)
```

* Output:

```
1 2 3
4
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