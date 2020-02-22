# First Operator

## Overview

Emit only the first item emitted by an Observable.

![](http://reactivex.io/documentation/operators/images/first.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, 3}).First()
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

### WithObservationStrategy

https://github.com/ReactiveX/RxGo/wiki/Options#withobservationstrategy