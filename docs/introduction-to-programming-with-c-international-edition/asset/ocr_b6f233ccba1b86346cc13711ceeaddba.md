As shown in Figure 6.6, the values of the arguments num1 and num2 are passed to n1 and n2, but n1 and n2 have their own memory locations independent of num1 and num2. Therefore, changes in n1 and n2 do not affect the contents of num1 and num2.

![](bbox=[0.15, 0.16, 0.85, 0.36])

FIGURE 6.6 The values of the variables are passed to the parameters of the function.

Another twist is to change the parameter name n1 in swap to num1. What effect does this have? No change occurs, because it makes no difference whether the parameter and the argument have the same name. The parameter is a variable in the function with its own memory space. The variable is allocated when the function is invoked, and it disappears when the function is returned to its caller.

The swap function attempts to swap two variables. After the function is invoked, though, the values of the variables are not swapped, because the values of variables are passed to the parameters. The original variables and parameters are independent. Even though the values in the called function are changed, the values in the original variables are not.

reference variable

So, can we write a function to swap two variables? Yes. The function can accomplish this by passing a reference to the variables. C++ provides a special type of variable—a reference variable—which can be used as a function parameter to refer to the original variable. You can access and modify the original data stored in that variable through its reference variable. A reference variable is an alias for another variable. To declare a reference variable, place the ampersand (&) in front of the variable or after the data type for the variable. For example, the following code declares a reference variable r that refers to variable count.

```
int &r = count;
```

or equivalently,

```
int& r = count;
```

equivalent notation

![](bbox=[0.3, 0.79, 0.35, 0.81])

Note The following notations for declaring reference variables are equivalent:

```
dataType &refVar;
dataType& refVar;
dataType & refVar;
```

The last notation is more intuitive and it clearly states that the variable refVar is of the type dataType&. For this reason, the last notation will be used in this book.