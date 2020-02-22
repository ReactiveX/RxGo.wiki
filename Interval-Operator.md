# Interval Operator

## Overview

Create an Observable that emits a sequence of integers spaced by a particular time interval.

![](http://reactivex.io/documentation/operators/images/interval.png)

## Example

```go
observable := rxgo.Interval(rxgo.WithDuration(5 * time.Second))
```

* Output:

```
0 // At second 5
1 // At second 10
2 // At second 15
3 // At second 20
...
```

## Options

### WithBufferedChannel

https://github.com/ReactiveX/RxGo/wiki/Options#withbufferedchannel

### WithContext

https://github.com/ReactiveX/RxGo/wiki/Options#withcontext