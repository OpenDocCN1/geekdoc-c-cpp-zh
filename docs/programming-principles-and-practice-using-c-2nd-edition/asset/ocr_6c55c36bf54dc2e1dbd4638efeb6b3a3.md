```
}
else {
    p->suc->pre = p->pre;
    p->pre->suc = p->suc;
    return p->suc;
}
```

We will leave the rest of the functions as an exercise, as we don't need them for our (all too simple) test. However, now we must face the central mystery of this design: Where is the data in the elements of the list? How do we implement a simple list of names represented by a C-style string? Consider:

```
struct Name {
    struct Link link; /* the Link required by List operations */
    char* p; /* the name string */
};
```

So far, so good, though how we get to use that Link member is a mystery; but since we know that a List likes its Links on the free store, we write a function creating Names on the free store:

```
struct Name* make_name(char* n)
{
    struct Name* p = (struct Name*)malloc(sizeof(struct Name));
    p->p = n;
    return p;
}
```

Or graphically:

![](bbox=[0.1, 0.69, 0.85, 0.9])