# Merge Operator

## Overview

Combine multiple Observables into one by merging their emissions.

![](http://reactivex.io/documentation/operators/images/merge.png)

## Example

```go
observable := rxgo.Merge([]rxgo.Observable{
	rxgo.Just([]interface{}{1, 2}),
	rxgo.Just([]interface{}{3, 4}),
})
```

* Output:

```
1
2
3
4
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