```
} // used as template-argument
[-end example]
```

Both nested classes and local classes are among C++’s many useful tools for information hiding and dependency management.

# Nested Functions: Overview

Some languages (but not C++) allow nested functions, which have similarities to nested classes. A nested function is defined inside another function, the “enclosing function,” such that:

+   - The nested function has access to the enclosing function’s variables; and
+   - The nested function is local to the enclosing function—that is, it can’t be called from elsewhere unless the enclosing function gives you a pointer to the nested function.

Just as nested classes can be useful because they help control the visibility of a class, nested functions can be useful because they help control the visibility of a function.

C++ does not have nested functions. But can we get the same effect? This brings us to the following key question.

+   3. C++ does not support nested functions. That is, we cannot write something like

```
// Example 33-3
//
int f( int i )
{
    int j = i*2;

    int g( int k ) // not valid C++
    {
        return j*k;
    }

    j += 4;
    return g( 3 );
}
```

Demonstrate how it is possible to achieve the same effect in standard C++, and show how to generalize the solution.

Yes, it is possible, with only a little code reorganization and a minor limitation.

The basic idea is to turn a function into a function object. This discussion, not coincidentally, will also serve to nicely illustrate some of the power of function objects.