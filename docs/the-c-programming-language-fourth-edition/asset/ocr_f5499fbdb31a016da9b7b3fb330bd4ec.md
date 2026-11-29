How does the object created by **new** get **deleted**?

Do we need a garbage collector?

Should we use a pool of **Matrix**es rather than the general **new**?

Do we need use-counted **Matrix** representations?

Should we redesign the interface of our **Matrix** addition?

ptg10564057

Must the caller of **operator+()** remember to **delete** the result?

What happens to the newly allocated memory if the computation throws an exception?

None of the alternatives are elegant or general.

# 17.6 Generating Default

# Operations

Writing conventional operations, such as a copy and a destructor, can be tedious and error-prone, so the compiler can generate them for us as needed. By default, a class provides: