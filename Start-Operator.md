# Start Operator

## Overview

Create an Observable that emits the return value of a function.

![](http://reactivex.io/documentation/operators/images/start.png)

## Example

```go
observable := rxgo.Start([]rxgo.Supplier{func(ctx context.Context) rxgo.Item {
	return rxgo.Of(1)
}, func(ctx context.Context) rxgo.Item {
	return rxgo.Of(2)
}})
```

* Output:

```
1
2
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