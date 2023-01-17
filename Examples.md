## Contents

- [Creating and Deleting Deque](Examples#creating-and-deleting-deque)
- [Use as Stack](Examples#use-as-stack)

## Creating and Deleting Deque.

```c
hDeque deck = DequeNew(string);
DequeFree(deck);
```

## Use as Stack

```c
hDeque deck = DequeNew(string);

DequePush(string, deck, "ground floor");
DequePush(string, deck, "first floor");
DequePush(string, deck, "second floor");

for (int i = 0; i < 3; i++){
    printf("going down the stairs: %s\n", DequePop(string, deck));
}

DequeFree(deck);
```