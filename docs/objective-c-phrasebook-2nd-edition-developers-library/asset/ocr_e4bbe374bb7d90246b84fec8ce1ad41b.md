# # Autorelease Pools

```
id returnObject(void)
{
    return [[NSObject new] autorelease];
}

int main(void)
{
    NSAutoreleasePool *pool = [NSAutoreleasePool
                        new];
    id obj = returnObject();
    [object retain];
    [pool drain];
    // Object becomes invalid here.
    // object release
    return 0;
}
```

From: autorelease.m

Aside from cycles, the biggest problem with reference counting is that there are short periods when no object really owns a particular reference. In C, deciding whether the caller or callee is responsible for allocating memory is a problem.

In something like the `sprinkf()` function, the caller allocates the space. Unfortunately, the caller doesn't actually know how much space is needed, so the `snprintf()` variant was added to let the callee know how much space is available. This can still cause problems, so the `asprintf()` version was added to let the callee allocate the space.

If the callee is allocating the space, who