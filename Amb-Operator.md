# Amb Operator

## Overview

Given two or more source Observables, emit all of the items from only the first of these Observables to emit an item.

![](http://reactivex.io/documentation/operators/images/amb.png)

## Example

```go
observable := rxgo.Amb([]rxgo.Observable{
	rxgo.Just([]interface{}{1, 2, 3}),
	rxgo.Just([]interface{}{4, 5, 6}),
})
```

* Output:

```
1
2
3
```
or
```
4
5
6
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