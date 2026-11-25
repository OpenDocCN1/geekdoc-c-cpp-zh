For ideas about when and how to use pointers, see §15.7 and §16.5.

A reference and a pointer are both implemented by using a memory address. They just use that address differently to provide you – the programmer – slightly different facilities.

# ## 16.2.1 Pointer and reference parameters

When you want to change the value of a variable to a value computed by a function, you have three choices. For example:

```
int incr_v(int x) { return x+1; }    // compute a new value and return it
void incr_p(int* p) { ++*p; }        // pass a pointer (dereference it and increment the result)
void incr_r(int& r) { ++r; }         // pass a reference
```

How do you choose? We think returning the value often leads to the most obvious (and therefore least error-prone) code; that is:

```
int x = 2;
x = incr_v(x);    // copy x to incr_v(); then copy the result out and assign it
```

We prefer that style for small objects, such as an int. In addition, if a “large object,” such as vector, has a move constructor (§17.4.4) we can efficiently pass it back and forth.

How do we choose between using a reference argument and using a pointer argument? Unfortunately, either way has both attractions and problems, so again the answer is less than clear-cut. You have to make a decision based on the individual function and its likely uses.

If you use a pointer as a function argument, the function has to beware that someone might call it with a null pointer, that is, with a nullptr. For example:

```
incr_p(nullptr);    // crash: incr_p() will try to dereference the null pointer
int* p = nullptr;
incr_p(p);          // crash: incr_p() will try to dereference the null pointer
```

This is obviously nasty. The person who writes incr_p() can protect against this:

```
void incr_p(int* p)
{
    if (p==nullptr)
        error("null pointer argument to incr_p()");
    ++*p;    // dereference the pointer and increment the object pointed to
}
```

But now incr_p() suddenly doesn’t look as simple and attractive as before. Chapter 4 discusses how to cope with bad arguments. In contrast, users of a reference (such as incr_r()) are entitled to assume that a reference refers to an object.

If “passing nothing” (passing no object) is acceptable from the point of view of the semantics of the function, we must use a pointer argument. However, “passing nothing” is not acceptable for our increment operation – hence the need for throwing an exception for p==nullptr.

So, the real answer is: “The choice depends on the nature of the function”.

+   * For tiny objects prefer pass-by-value. By “tiny,” we mean one or two values of built-in types (e.g., two doubles), or one or two class objects of equivalent size.