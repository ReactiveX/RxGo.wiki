# ElementAt Operator

## Overview

Emit only item n emitted by an Observable.

![](http://reactivex.io/documentation/operators/images/elementAt.png)

## Example

```go
observable := rxgo.Just([]interface{}{0, 1, 2, 3, 4}).ElementAt(2)
```

* Output:

```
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