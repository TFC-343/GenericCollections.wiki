Creates a new empty [Deque](Deque) and returns a handle to it.

## Syntax

```c
hDeque DequeNew(
    [in] TYPE T;
);
```

## Paramaters

`[in] T`
`Type: TYPE`

The type which the Deque is to store.

## Return value

`Type: hDeque`

The handle to the new Deque: [hDeque](hDeque).

## Remarks

Allocates memory, must use [DequeFree](DequeFree) to free memory.

## See also

- [Deque](Deque)
- [hDeque](hDeque)
- [DequeFree](DequeFree)