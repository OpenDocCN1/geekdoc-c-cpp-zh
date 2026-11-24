```
void f(int v)
{
    int a1[MAX]; /* OK */
    switch (v) {
    case 1:
    /* ... */
    break;
    case MAX: /* OK */
    /* ... */
    break;
    }
}
```

The name of the macro MAX is replaced by the characters 30, which is the value of the macro; that is, the number of elements of a1 is 30 and the value in the second case label is 30. We use all capital letters for the MAX macro, as is conventional. This naming convention helps minimize errors caused by macros.

# 27.8 Macros

Beware of macros: in C there are no really effective ways of avoiding macros, but their use has serious side effects because they don’t obey the usual C (or C++) scope and type rules. Macros are a form of text substitution. See also §A.172.

How do we try to protect ourselves from the potential problems of macros apart from (relying on C++ alternatives and) minimizing their use?

+   - Give all macros we define ALL_CAPS names.
+   - Don’t give anything that isn’t a macro an ALL_CAPS name.
+   - Never give a macro a short or “cute” name, such as max or min.
+   - Hope that everybody else follows this simple and common convention.

The main uses of macros are

+   - Definition of “constants”
+   - Definition of function-like constructs
+   - “Improvements” to the syntax
+   - Control of conditional compilation

In addition, there is a wide variety of less common uses.

We consider macros seriously overused, but there are no reasonable and complete alternatives to the use of macros in C programs. It can even be hard to