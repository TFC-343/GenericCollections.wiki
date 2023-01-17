## Syntax

```c
typedef struct internal_Partition{
    int                       max_size;
    struct internal_Partition *next;
    bool                      is_last;
    struct internal_Partition *prev;
    bool                      is_first;
    int                       top;
    int                       bottom;
    void                      **data;
} internal_Partition;
```

## Members

`max_size`

Type: int

the total space for data in the partition will always be [DEQUE_MAX_SIZE](DEQUE_MAX_SIZE)