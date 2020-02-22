# Count Operator

## Overview

Count the number of items emitted by the source Observable and emit only this value.

![](http://reactivex.io/documentation/operators/images/Count.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, 3}).Count()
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