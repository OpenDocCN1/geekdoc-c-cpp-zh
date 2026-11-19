```
pointerArith.cpp:6: warning: unused variable 'x'
src/arrays> ./a.out
What's next: 6
What's next: 9
What's next: -1080256152
What's next: 12
```

Notice that neither the compiler nor the runtime system reported an error message. There was a warning that we did not use the variable x for anything, however. C++ happily reads from arbitrary memory addresses and reports them in the type of your choice, giving the C++ developer great power and many opportunities to make great errors.

# 21.6 Arrays, Functions, and Return Values

As in C, the declared return type of a function cannot be array (e.g., it cannot look like int [] or char [] or Point []). Returning (addresses of) arrays from functions that are pointer-typed is allowed. However, this is not recommended in the public interface of a class.

You have seen that an array is a piece of unprotected memory. A class that encapsulates that memory should not have public member functions that return pointers to it. Doing so opens up the possibility for incorrect use of the memory by client code. A properly designed class completely encapsulates all interactions with any arrays used in the implementation of that class.

Arrays are never passed to functions by value; i.e., the array elements are not copied. If a function is called with an array in its argument list, for example,

```
int a[] = {10, 11, 12, 13, 14, 15};
void f(int a[]) {
    [...]
}
f(a);
[...]
```

then the actual value passed is only a pointer to the first element in the array. Example 21.6 demonstrates this by showing functions that pass and return arrays.