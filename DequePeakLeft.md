Returns the value at the bottom of the [Deque](Deque).

## Syntax

```c
T DequePeak(
   [in] TYPE   T;
   [in] hDeque deck;
);
```

## Parameters

`[in] T`
`Type: TYPE`

The type of the data stored in the Deque.

`[in] deck`
`Type: hDeque`

The handle to the Deque.

## Return value

Returns the data at the top of the Deque, return type is same as `T`.

## See also

- [Deque](Deque)
- [DequePushLeft](DequePushLeft)
- [DequePopLeft](DequePopLeft)
- [DequePeak](DequePeak)