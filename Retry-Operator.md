# Retry Operator

## Overview

Implements a retry if a source Observable sends an error, resubscribe to it in the hopes that it will complete without error.

![](http://reactivex.io/documentation/operators/images/retry.png)

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, errors.New("foo")}).Retry(2)
```

* Output:

```
1
2
1
2
1
2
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