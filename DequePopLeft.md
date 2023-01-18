Takes the data off the bottom of the [Deque](Deque) and returns it.

## Syntax

```c
T DequePop(
   [in]       TYPE   T;
   [int, out] hDeque deck;
);
```

## Parameters

`[in] T`
`Type: TYPE`

The type of the data stored in the Deque.

`[in, out] deck`
`Type: hDeque`

A handle to the Deque.

## Return value

Returns the value of the data that was at the top of the Deque
Has type `T`.

## See also

- [Deque](Deque)
- [DequePushLeft](DequePushLeft)
- [DequePeakLeft](DequePeakLeft)
- [DequePop](DequePop)