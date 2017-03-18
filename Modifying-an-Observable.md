## Modifying an Observable

When we say "modifying an `Observable`", what we mean is "creating a new `Observable` consisting of modified items". 

**RxGo** does not rely on pointers and always return a new stream in a functional sense. This means that in the following code, `s2` is a new instance of `Observable` created `Filter` operator of `s1`:

```go

s2 := s1.Filter(func(i interface{}) bool {
        if _, ok := i.(int); ok {
                return i < 100
        }
        return false       
})

```