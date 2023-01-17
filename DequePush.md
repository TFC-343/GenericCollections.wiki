Pushes data to the top of a [Deque](Deque).

## Syntax

```c
void DequePush(
   [in]      TYPE   type;
   [in, out] hDeque deck;
   [in]      ...    new_data;
);
```

## Peramters

`[in] type`
`Type: TYPE`

The type of data being pushed into the Deque.

`[in, out] deck`
`Type: hDeque`

The handle to the Deque being changed.

`[in] new_data`

The data being pushed to the Deque.

## See also

- [Deque](Deque)
- [DequePeak](DequePeak)
- [DequePop](DequePop)
- [DequePushLeft](DequePushLeft)
