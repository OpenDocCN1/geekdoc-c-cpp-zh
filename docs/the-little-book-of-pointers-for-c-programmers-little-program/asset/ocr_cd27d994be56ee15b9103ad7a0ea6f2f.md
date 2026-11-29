The address of `list` is passed to `queue_length()`:

```
queue_length(&list)
```

# # Pointer parameters

Look at the declaration of the parameter `queue` in the `queue_length()` function:

```
int queue_length(LIST *queue)
```

Clearly this shows that `queue` is a pointer to `LIST`. And yet my code doesn't pass a *pointer* to the function. It passes an *address*:

```
queue_length(&list)
```

It turns out that when a parameter is declared as a pointer, its value may be initialized either by passing a pointer or by passing an address. When a *pointer* is passed, the value of the pointer parameter is initialized with the value of the pointer argument. When an *address* is passed, the value of the pointer parameter is initialized with the address.

In `queue_length()` I declare a `temp` variable which is a pointer to `LISTITEM` and I assign to `temp` the *first* pointer in the `LIST` struct (the struct pointed to by `queue`):

```
temp = queue->first;
```

When the queue is empty, the `list` struct's pointers (remember that `queue` points to the `list` struct) will be pointing to the `list` struct itself. So my code tests to see if `temp` points to `list`. Since `temp` is a pointer to `LISTITEM`, not to `LIST`, I have had to cast `queue` to a pointer to `LISTITEM` when testing this. If `temp` *does* point to `list` then the queue is empty and the function exits:

```
if (temp == (LISTITEM*)queue) {
    temp = NULL;
    break;
}
```

The `length` variable was initialized to 0 earlier in the function, so if the queue is empty, 0 is the value that's returned. Otherwise, the code keeps moving through the