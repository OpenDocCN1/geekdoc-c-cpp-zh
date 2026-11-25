# LISTING 12.8 Continued

```
33: {
34: return ERROR; // simple error code
35: }
36: else
37: {
38: rSquared = n*n;
39: rCubed = n*n*n;
40: return SUCCESS;
41: }
42: }
```

Here's sample output for the ReturnReference program:

```
Enter a number (0-20): 3
number: 3
square: 9
cubed: 27
```

The ReturnReference program is identical to the ReturnPointer program with two exceptions. The ERR_CODE enumeration makes the error reporting a bit more explicit on lines 34 and 40, and the error handling on line 17.

The larger change, however, is that factor() is now declared to take references to squared and cubed rather than pointers. This makes the manipulation of these parameters much simpler and easier to understand.

# Summary

During this hour, you worked with references, which serve a similar purpose to pointers and are sometimes mistaken for them. The difference is that pointers are variables holding the address of an object, whereas references are aliases to an object.

It's important to understand how pointers and references are distinct.

A reference is an alias to another object, which is called the target. The reference serves as an alternate name for the target. Any actions taken to the reference actually affect the target.

References provide the power of pointers with simpler syntax.

# Q&A

Q. Why use references if pointers can do everything references can?
A. References are easier to use and understand. The indirection is hidden, and there is no need to repeatedly dereference the variable.