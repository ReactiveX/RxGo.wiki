# Unmarshal Operator

## Overview

Transform the items emitted by an Observable by applying an unmarshaller function (`func([]byte, interface{}) error`) to each item. It takes a factory function that initializes the target structure.

## Example

```go
type customer struct {
	ID int `json:"id"`
}

observable := rxgo.Just([][]byte{
	[]byte(`{"id":1}`),
	[]byte(`{"id":2}`),
}).Unmarshal(json.Unmarshal,
	func() interface{} {
		return &customer{}
	})
```

* Output:

```
&{ID:1}
&{ID:2}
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