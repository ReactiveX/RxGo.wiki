# LastOrDefault Operator

## Overview

Similar to `Last`, but you pass it a default item that it can emit if the source Observable fails to emit any items.

![](http://reactivex.io/documentation/operators/images/lastOrDefault.png)

## Example

```go
observable := rxgo.Empty().LastOrDefault(1)
```

* Output:

```
1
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