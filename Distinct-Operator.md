# Distinct Operator

## Overview

Suppress duplicate items emitted by an Observable.

![](http://reactivex.io/documentation/operators/images/distinct.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, 2, 3, 4, 4, 5}).
	Distinct(func(_ context.Context, i interface{}) (interface{}, error) {
		return i, nil
	})
```

* Output:

```
1
2
3
4
5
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

### WithPool

https://github.com/ReactiveX/RxGo/wiki/Options#withpool

### WithCPUPool

https://github.com/ReactiveX/RxGo/wiki/Options#withcpupool