# Last Operator

## Overview

Emit only the last item emitted by an Observable.

![](http://reactivex.io/documentation/operators/images/last.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, 3}).Last()
```

* Output:

```
3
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