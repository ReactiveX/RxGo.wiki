## What is an Observable?
Observable is a sequence of synchronous events or values which is capable of being observed by an `Observer` and calling its `OnNext`, `OnError`, and `OnDone` methods. There are two flavors of Observable: `Observable` and `Connectable`.

Observables are implemented using Go channels. One of the future goals is to make this RxGo composeable and users should be able to implement custom Observables from any sequence that implements a certain interface such as `Iterator`.

## Creating an Observable
To create an `Observable`, import the package:
```go

import "github.com/jochasinga/rx/observable"

```
The following are operators used to build an `Observable`:

### Just
create an Observable that emits a particular item.    

<img src="http://reactivex.io/documentation/operators/images/just.c.png" width="600" />

The `Just` operator converts an item into an Observable that emits that item.
`Just` is similar to [From](#From), but note that `From` will dive into an `Iterable` to pull out items to emit, while `Just` will simply emit the array or Iterable or what-have-you as it is, unchanged, as a single item. 

`Just` accepts variable numbers of arguments.

```go

stream := observable.Just(item1, item2, ..., itemN)

```

### From
convert various other objects and data types into Observables.

<img src="http://reactivex.io/documentation/operators/images/from.c.png" width="600" />

When you work with Observables, it can be more convenient if all of the data you mean to work with can be represented as Observables, rather than as a mixture of Observables and other types. This allows you to use a single set of operators to govern the entire lifespan of the data stream.

Any type needs to implement `Iterator` in order to be used with `From`. Thus, it is a common pattern to convert a slice or a channel into an `Iterable` to implement the interface.

```go

it, err := iterable.New([]int{1, 2, 5, 8, 12})
if err != nil {
        log.Panic(err)
}
stream := observable.From(it)

```

> You can create an `Iterable` by the `New` constructor from the `iterable` package.

### Start
create an Observable that emits the return value of a function-like directive

<img src="http://reactivex.io/documentation/operators/images/start.c.png" width="600" />

The `Start` operator accepts a variable numbers of `fx.EmittableFunc` which is a directive-like function type used to wrap around any operation which eventually returns a value. `Start` is async and whichever value is returned first will be emitted first on the resulting `Observable`.

```go

op1 := func() interface{} {
        user, err := queryDB(userId)
        if err != nil {
                return err
        }
        return user
}

op2 := func() interface{} {
        res, err := http.Get(dstURL)
        if err != nil {
                return err
        }
        return res
}

op3 := func() interface{} {
        <-time.After(500 * time.Millisecond)
        return "Just chillin'"
}

stream := observable.Start(op1, op2, op3)  // order of arguments does not matter.

```

### Empty
create an Observable that emits no items but terminates normally

<img src="http://reactivex.io/documentation/operators/images/empty.c.png" width="600" />

The `Empty` operator generates Observables with very specific and limited behavior. These are useful for testing purposes, and sometimes also for combining with other Observables or as parameters to operators that expect other Observables as parameters. 

## Interval
create an Observable that emits a sequence of integers spaced by a given time interval

<img src="http://reactivex.io/documentation/operators/images/interval.c.png" width="600" />

The `Interval` operator returns an Observable that emits an infinite sequence of ascending integers, with a constant interval of time of your choosing between emissions. Since this goes on infinitely on another goroutine, a clean way to use this operator is to inject a`chan struct{}` as the first argument in order to send a "TERM" signal to the goroutine.

```go

// Emit incremental number every 2 seconds
done := make(chan struct{})
s := observable.Interval(done, 2 * time.Second) 

```

`nil` needs to be passed in explicitly if no `term` channel is to be provided to remind the caller of a potential memory leak from a long-running goroutine.

##Range

create an Observable that emits a particular range of sequential integers

<img src="http://reactivex.io/documentation/operators/images/range.c.png" />

```go

s := observable.Range(1, 100)
wait := s.Subscribe(handlers.NextFunc(func(item) {
        fmt.Println(item)
}))
<-wait

// => print out 1 to 99

```


