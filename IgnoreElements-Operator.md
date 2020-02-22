# IgnoreElements Operator

## Overview

Do not emit any items from an Observable but mirror its termination notification.

![](http://reactivex.io/documentation/operators/images/ignoreElements.c.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, errors.New("foo")}).
	IgnoreElements()
```

* Output:

```
foo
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