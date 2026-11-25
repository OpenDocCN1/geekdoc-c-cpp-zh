```
T& operator[] (int n);            // access: return reference
const T& operator[] (int n) const;

T* data() { return elem; }        // conversion to T*
const T* data() const { return elem; }

int size() const { return N; }

};
```

We can use array (see also §20.7) like this:

```
array<int,256> gb;                // 256 integers
array<double,4> ad = { 0.0, 1.1, 2.2, 3.3, 4.4, 5.5 };
const int max = 1024;
```

```
void some_fct(int n)
{
    array<char,max> loc;
    array<char,n> oops;           // error: the value of n not known to compiler
    ...
    array<char,max> loc2 = loc;   // make backup copy
    ...
    loc = loc2;                   // restore
}
```

Clearly, array is very simple – much simpler and less powerful than vector – so why would anyone want to use an array rather than a vector? One answer is “efficiency.” We know the size of an array at compile time, so the compiler can allocate static memory (for global objects, such as gb) and stack memory (for local objects, such as loc) rather than using the free store. When we do range checking, the checks can be against constants (the size parameter N). For most programs the efficiency improvement is insignificant, but if you are writing a crucial system component, such as a network driver, even a small difference can matter. More importantly, some programs simply can’t be allowed to use the free store. Such programs are typically embedded systems programs and/or safety-critical programs (see Chapter 25). In such programs, array gives us many of the advantages of vector without violating a critical restriction (no free store use).

Let’s ask the obvious question: not “Why can’t we just use vector?” but “Why not just use built-in arrays?” As we saw in §18.6, arrays can be rather ill behaved: they don’t know their own size, they convert to pointers at the slightest provocation, they don’t copy properly: like vector, array doesn’t have those problems. For example: