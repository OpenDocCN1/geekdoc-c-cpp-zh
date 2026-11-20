# Output:

```
Enter the count :
5
Enter num :
12
Enter num :
5
Enter num :
7
Enter num :
9
Enter num :
8
Entered elements :
12
5
7
9
8
```

# Differences Between Malloc() and New()?

+   • The new operator generates an object by calling the procedure, but the malloc() method does not. The function is called by the new operator, whereas the destructor is called by the delete operator to destroy the object. The most important contrast between malloc() and new is this.

+   • Malloc() is a predefined function in the stdlib header file, while new is an operator.

+   • Overloading the new operator is possible, but not with the malloc() function.