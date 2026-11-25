```
81: {
82:     std::cout << "New value for valOne: ";
83:     std::cin >> rValOne;
84:     std::cout << " New value for valTwo: ";
85:     std::cin >> rValTwo;
86: }
```

Here's sample output using five user-selected options:

```
(1) Change Values (2) Square (3) Cube (4) Swap: 1
(1) Change Values (2) Square (3) Cube (4) Swap: 2
(1) Change Values (2) Square (3) Cube (4) Swap: 3
(1) Change Values (2) Square (3) Cube (4) Swap: 4
(1) Change Values (2) Square (3) Cube (4) Swap: 2
New Value for valOne: 2
New Value for valOne: 2
New Value for valTwo: 3
x: 2 y: 3
x: 4 y: 9
x: 64 y: 729
x: 729 y: 64
x: 531441 y: 4096
```

In the for loop beginning on line 16, the user is asked to pick the functions to invoke. Each member of the array is assigned the address of the appropriate function. In the loop on lines 40-44, each function is invoked in turn. Line 42 executes the function whose address is stored in the pFuncArray array. The result is displayed after each invocation.

> As mentioned at the beginning of the book, these projects do not guard against invalid user input. If a value other than 1, 2, 3, or 4 is selected in the ArrayFunction program, it tries to call an undefined function on line 36 and falls with an error.

# Passing Pointers to Functions to Other Functions

The pointers to functions (and arrays of pointers to functions, for that matter) can be passed to other functions that may take action and then call the right function using the pointer.

For example, you might improve the ArrayFunction program by passing the chosen function pointer to another function (outside of main() ) that will display the values, invoke the function, and then show them again. The FunctionPasser program (Listing 20.7) shows how this is done.