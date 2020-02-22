# DefaultIfEmpty Operator

## Overview

Emit items from the source Observable, or a default item if the source Observable emits nothing.

![](http://reactivex.io/documentation/operators/images/defaultIfEmpty.c.png)

## Example

```go
observable := rxgo.Empty().DefaultIfEmpty(1)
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