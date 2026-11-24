Basically, we define a resource as something that is acquired and must be given back (released) or reclaimed by some “resource manager.” The simplest example is free-store memory that we acquire using new and return to the free store using delete. For example:

```
void suspicious(int s, int x)
{
    int* p = new int[s]; // acquire memory
    // ...
    delete[] p; // release memory
}
```

As we saw in §174.6, we have to remember to release the memory, and that’s not always easy to do. When we add exceptions to the picture, resource leaks can become common; all it takes is ignorance or some lack of care. In particular, we view code, such as suspicious(), that explicitly uses new and assigns the resulting pointer to a local variable with great suspicion.

# 19.5.1 Potential resource management problems

One reason for suspicion of apparently innocuous pointer assignments such as

```
int* p = new int[s]; // acquire memory
```

is that it can be hard to verify that the new has a corresponding delete. At least suspicious() has a delete[] p; statement that might release the memory, but let’s imagine a few things that might cause that release not to happen. What could we put in the ... part to cause a memory leak? The problematic examples we find should give you cause for thought and make you suspicious of such code. They should also make you appreciate the simple and powerful alternative to such code.

Maybe p no longer points to the object when we get to the delete:

```
void suspicious(int s, int x)
{
    int* p = new int[s]; // acquire memory
    // ...
    if (x) p = q; // make p point to another object
    // ...
    delete[] p; // release memory
}
```

We put that if (x) there to be sure that you couldn’t know whether we had changed the value of p. Maybe we never get to the delete: