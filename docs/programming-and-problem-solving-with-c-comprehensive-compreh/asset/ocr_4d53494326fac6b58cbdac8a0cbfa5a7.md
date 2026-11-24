structure.

# 14.1 Dynamic Data

In Chapter 9, we described two categories of program data in C++: static data and automatic data. Any global variable is static, as is any local variable explicitly declared as static. The lifetime of a static variable is the lifetime of the entire program. In contrast, an automatic variable—a local variable not declared as static—is allocated (created) when control reaches its declaration and is deallocated (destroyed) when control exits the block in which the variable is declared.

With the aid of pointers, C++ provides a third category of program data: dynamic data. Dynamic variables are not declared with ordinary variable declarations; instead, they are explicitly allocated and deallocated at execution time by means of two special operators, new and delete. When a program requires an additional variable, it uses new to allocate the variable. When the program no longer needs the variable, it uses delete to deallocate it. The lifetime of a dynamic variable is, therefore, the time between the execution of new and the execution of delete. The advantage of being able to create new variables at execution time is clear: We don't have to create any more variables than we actually need.

> Dynamic data Variables created during execution of a program by means of special operations. In C++. These operations are new and delete.

# Allocating Dynamic Data

The new operation has two forms, one for allocating a single variable and one for allocating an array. Here is the syntax template:

```
new DataType
new DataType [ IntExpression ]
```

The first form is used for creating a single variable of type DataType. The second form creates an array whose elements are of type DataType; the desired number of array elements is given by IntExpression.

Here is an example that demonstrates both forms of the new operation: