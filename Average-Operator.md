# Average Operator

## Overview

Calculate the average of numbers emitted by an Observable and emits this average.

![](http://reactivex.io/documentation/operators/images/average.png)

## Instances

* AverageFloat32
* AverageFloat64
* AverageInt
* AverageInt8
* AverageInt16
* AverageInt32
* AverageInt64

## Example

```go
observable := rxgo.Just([]interface{}{1, 2, 3, 4}).AverageInt()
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

### WithPool

https://github.com/ReactiveX/RxGo/wiki/Options#withpool

### WithCPUPool

https://github.com/ReactiveX/RxGo/wiki/Options#withcpupool