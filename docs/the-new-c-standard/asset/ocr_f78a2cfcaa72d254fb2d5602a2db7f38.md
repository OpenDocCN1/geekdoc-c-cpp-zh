# Commentary

This case deals with an implicit return statement without an expression (omitting an expression from an explicit return statement in a function returning an object type is a constraint violation). There is a body of existing code that omits an explicit return statement because it is known that the caller does not access a returned value. Rather than specifying this case as a constraint violation, requiring translators to issue a diagnostic, rendering a (allegedly large) body of existing code non-conforming, the Committee specified undefined behavior (this exact wording also appears in the C90 Standard).

# C++

> Flowing off the end of a function is equivalent to a return with no value; this results in undefined behavior in a value-returning function.

The C++ Standard does not require that the caller use the value returned for the behavior to be undefined; this behavior can be deduced without any knowledge of the caller.

```
int f(int p1)
{
    if (p1 > 10)
        return 2;
}

void g(void)
{
    int loc = f(11);

    f(2); /* does not change the conformance status of the program */
} // undefined behavior
```

# Other Languages

This behavior is common to many programming languages.

# Common Implementations

The usual behavior is for the value of the function call to be whatever happens to be held in the storage location used to hold the return value, when the terminating } is reached.

# Coding Guidelines

The } that terminates a function is reached for one of two reasons:

+   1. it was not intended to occur and the author of the function body has made a mistake. These coding guidelines are not intended to recommend against the use of constructs that are obviously faults,
+   2. it is intended to occur in certain situations. This intended usage creates a dependency between the calls that do not access the value returned and the control flow in the function definition that results in no defined value being returned in some situations.

Adhering to a guideline recommending that the terminating } in a function not be reached may require adding a return statement, with an associated expression. Adding such a statement raises various questions, including the following:

+   • What value should be returned by this statement? On the basis that the statement is never intended to be executed any value will suffice. A case can be made for zero in that this value is more likely to be within the bounds of expected return values and may not have any significant affect on subsequent