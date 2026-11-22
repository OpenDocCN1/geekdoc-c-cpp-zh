```
id a = [@"a" mutableCopy];
__block id b = [@"b" mutableCopy];
unsinged long(__refcountTA) = (^)
{
    return (a retainCount);
};
unsinged long(__refcountB) = (^)
{
    return (b retainCount);
};
printf("%d %d\n", refcountA(), refcountB());
refcountA = Block_copy(refcountA);
refcountB = Block_copy(refcountB);
printf("%d %ld\n", refcountA(), refcountB());
[refcountTA release]; [refcountB release];
printf("%d %ld %ld\n", [a retainCount], [b
retainCount]);
```

From: blockRetain.m

a second time, it is not. When the block is destroyed, the object is released.

```
1 1
2 1
3 1 1159221540608649675
```

Output from: blockRetain.m

This is not the case for the second block. This block has been freed, so sending it a message has undefined behavior. In this particular run, it returned some data from a random memory location. It might alternatively crash.

It is your responsibility to ensure that the object remains valid for as long as one or more of the blocks persists. This is very difficult to do correctly, because blocks, unlike objects, do not