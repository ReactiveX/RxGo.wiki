# FromChannel Operator

## Overview

Create a cold observable from a channel.

## Example

```go
ch := make(chan rxgo.Item)
observable := rxgo.FromChannel(ch)
```

The items are buffered in the channel until an Observer subscribes.