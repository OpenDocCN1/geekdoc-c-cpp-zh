| Reserved Words |
|---|
| and | bitor | not_eq | xor |
| and_eq | compl | or | xor_eq |
| bitand | not | or_eq | |

| DO | DON'T |
|---|---|
| **DO** give variables descriptive names, even if doing so makes them long.

**DO** check whether your team is following certain naming conventions and follow them.

**DO** initialize variables: Use list initialization to avoid narrowing conversion errors. | **DON'T** give variables names that are too short or that contain just a character.

**DON'T** give variables names that use exotic acronyms known only to you.

**DON'T** give variables names that are reserved C++ keywords as they won't compile. |

# ## Summary

In this lesson, you learned about using memory to store values temporarily in variables and constants. You learned that a variable has a size determined by its type and that the operator `sizeof()` can be used to determine the size of a variable. You got to know different types of variables, such as `bool`, `int`, and so on, and that they are to be used to contain different types