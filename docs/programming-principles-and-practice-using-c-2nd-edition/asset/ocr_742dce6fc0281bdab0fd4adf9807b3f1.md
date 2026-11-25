```
struct Link* curr = lst->first;
while(curr) {
    struct Link* next = curr->succ;
    free(curr);
    curr = next;
}
lst->first = lst->last = 0;
}
```

Note the way we traverse using the suc member of Link. We can't safely access a member of a struct object after that object has been free()d, so we introduce the variable next to hold our position in the List while we free() a link.

If we didn't allocate all of our Links on the free store, we had better not call clear(), or clear() will create havoc.

The destroy() function is essentially the opposite of create(), that is, a sort of combination of a destructor and a delete:

```
void destroy(struct List* lst) /* free all elements of lst, then free lst */
{
    assert(lst);
    clear(lst);
    free(lst);
}
```

Note that we are making no provisions for calling a cleanup function (destructor) for the elements represented by links. This design is not a completely faithful imitation of C++ techniques or generality – it couldn't and probably shouldn't be.

The push_back() function – adding a Link as the new last link – is pretty straightforward:

```
void push_back(struct List* lst, struct Link* p) /* add p at end of lst */
{
    assert(lst);
    {
        struct Link* last = lst->last;
        if (last) {
            last->succ = p; /* add p after last */
            p->pre = last;
        }
        else {
            lst->first = p; /* p is the first element */
            p->pre = 0;
        }
    }
```