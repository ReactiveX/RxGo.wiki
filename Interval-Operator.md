# Interval Operator

## Overview

Create an Observable that emits a sequence of integers spaced by a particular time interval.

![](http://reactivex.io/documentation/operators/images/interval.png)

## Example

```go
observable := rxgo.Interval(rxgo.WithDuration(time.Millisecond))
```

* Output:

```
0
1
2
3
etc.
```

## Options

### WithBufferedChannel

https://github.com/ReactiveX/RxGo/wiki/Options#withbufferedchannel

### WithContext

https://github.com/ReactiveX/RxGo/wiki/Options#withcontext