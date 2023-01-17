## Syntax

```c

typedef struct internal_Deque{
    internal_Partition *start;
    internal_Partition *end;

} internal_Deque, *pDeque;

```

## Members

`start`

Type: internal_Partition *

A pointer to the left-most partition 

`end`

Type: internal_Partition *

A pointer to the right-most partition 

## Remarks

This type is only intended to be used as completely opaque handle created using [DequeNew](DequeNew) and used by methods.

## See also

- [DequeNew](DequeNew)
- [DequeFree](DequeFree)

### Methods

...
