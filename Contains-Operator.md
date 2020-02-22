# Contains Operator

## Overview

Determine whether an Observable emits a particular item or not.

![](http://reactivex.io/documentation/operators/images/contains.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, 3}).Contains(func(i interface{}) bool {
	return i == 2
})
```

* Output:

```
true
```

## Options

### WithBufferedChannel

https://github.com/ReactiveX/RxGo/wiki/Options#withbufferedchannel

### WithContext

https://github.com/ReactiveX/RxGo/wiki/Options#withcontext

### WithPool

https://github.com/ReactiveX/RxGo/wiki/Options#withpool

### WithCPUPool

https://github.com/ReactiveX/RxGo/wiki/Options#withcpupool

### WithObservationStrategy

https://github.com/ReactiveX/RxGo/wiki/Options#withobservationstrategy

### WithErrorStrategy

https://github.com/ReactiveX/RxGo/wiki/Options#witherrorstrategy