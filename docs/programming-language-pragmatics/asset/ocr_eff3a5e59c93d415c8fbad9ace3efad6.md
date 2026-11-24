```
try {
    ...
    if (something_unexpected)
        throw my_error("oops");
    ...
    cout << "everything's ok\n";
    ...
} catch (my_error e) {
    cout << e.explanation << "\n";
}
```

If something_unexpected occurs, this code will throw an exception of class my_error. This exception will be caught by the catch block, whose parameter, e, has a matching type (here assumed to have a string field named explanation). The catch block will then execute in place of the remainder of the try block. Code blocks with handlers can nest:

# EXAMPLE 9.36 Nested try blocks

```
try {
    ...
    try {
        ...
        if (something_unexpected)
            throw my_error("oops!");
        ...
        cout << "everything's ok\n";
        ...
    } catch (some_other_error e1) {
        cout << "not this one\n";
    }
    ...
} catch (my_error e) {
    cout << e.explanation << "\n";
}
```

When the exception is thrown, control transfers to the innermost matching handler within the current subroutine.

# EXAMPLE 9.37 Propagation of an exception out of a called routine

If there is no matching handler in the current subroutine, then the subroutine returns abruptly and the exception is re raised at the point of call:

```
try {
    ...
    foo();
    ...
    cout << "everything's ok\n";
    ...
} catch (my_error e) {
    cout << e.explanation << "\n";
}
void foo() {
    ...
    if (something_unexpected)
        throw my_error("oops!");
    ...
}
```