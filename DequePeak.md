Returns the value at the top of the [Deque](Deque).

## Syntax

```c
T DequePeak(
   [in] TYPE   T;
   [in] hDeque deck;
);
```

## Perammaters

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
- [DequePush](DequePush)
- [DequePop](DequePop)
- [DequePeakLeft](DequePeakLeft)