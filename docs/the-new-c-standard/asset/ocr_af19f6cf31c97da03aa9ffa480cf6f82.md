```
int f(signed char p_l);
int g(void)
{
    return f('0'); /* Argument converted to type signed char. */
}
```

(In the determination of type compatibility and of a composite type, each parameter declared with function or array type is taken as having the adjusted type and each parameter declared with qualified type is taken as having the unqualified version of its declared type.)

# Commentary

This specifies the relative ordering of requirements on adjusting types, creating composite types and determining type compatibility. While the composite type of a parameter is always its unqualified type, the wording of the response to DR #040 question 1 explains how composite types are to be treated.

> The type of a parameter is independent of the composite type of the function. ...

In the body of a function the type of a parameter is the type that appears in the function definition, not any composite type. In the following example DR_040_a and DR_040_b have the same composite types, but the parameter types are not the same in the bodies of their respective function definitions.

```
void DR_040_a(const int c_p);
{
    void DR_040_a(int p)
    {
    p=1;    /* Not a constraint violation. */
    }
}
void DR_040_b(int p);
{
    void DR_040_b(const int c_p)
    {
    c_p=1;    /* A constraint violation. */
    }
}
```

Calls to functions will make use of information contained in the composite type. The fact that any parameter types, in the composite type, will be unqualified is not significant because it is the unqualified parameter type that is used when processing the corresponding arguments.

# C90

The C90 wording:

> (For each parameter declared with function or array type, its type for these comparisons is the one that results from conversion to a pointer type, as in 6.7.1. For each parameter declared with qualified type, its type for these comparisons is the unqualified version of its declared type.)

was changed by the response to DR #013 question 1 (also see DR #017q15 and DR #040q1).

# C++

The C++ Standard does not define the term composite type. Neither does it define the concept of compatible type, it requires types to be the same.

The C++ Standard transforms the parameters' types and then:

> If a storage-class-specifier modifies a parameter type, the specifier is deleted. [Example: register char* becomes char* --end example] Such storage-class-specifiers affect only the definition of the parameter within the body of the function; they do not affect the function type. The resulting list of transformed parameter types is the function's parameter type list.