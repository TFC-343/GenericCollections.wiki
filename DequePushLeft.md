Pushes data to the bottom of the [Deque](Deque).

## Syntax

```c
void DequePushLeft(
   [in]      TYPE   T;
   [in, out] hDeque deck;
   [in]      ...    new_data;
);
```

## Parameters

`[in] T`
`Type: TYPE`

The type of data being pushed into the Deque.

`[in, out] deck`
`Type: hDeque`

The handle to the Deque.

`[in] new_data`

The data being pushed to the Deque.


## See also

- [Deque](Deque)
- [DequePeakLeft](DequePeakLeft)
- [DequePopLeft](DequePopLeft)
- [DequePush](DequePush)