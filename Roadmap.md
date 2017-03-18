## Roadmap

Some things which are definitely on the punch list are:

- **Add more Rx operators**    
    Add as many operators to `Observable` (and `Connectable`) as possible.

- **Promoting `Observer`to an interface**    
    It's being worked on right now at the moment in `dev` branch. This will give more flexibility to subscribing.

- **Promoting `Observable` to an interface**    
    This will make the code more extensible and the current `Connectable` can be an extension to `Observable`. The idea is to actually extend `Observable` interface from the existing `Iterator`interface.

- **Unsubscribing from an `Observer`**    
    Since no pointers are used, unsubscribing is something to be fleshed out. It could be done using a channel to communicate to the target `Observable`. See the `observable.Interval` operator for info.