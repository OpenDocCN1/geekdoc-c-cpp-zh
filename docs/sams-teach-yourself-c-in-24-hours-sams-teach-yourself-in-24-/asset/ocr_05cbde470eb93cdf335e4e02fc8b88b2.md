The program produces the following output:

```
First area: 10000
Second area: 60000
Third area: 24000
```

On line 3, the findArea() prototype specifies that the function takes three integer parameters, the last two with default values.

The function computes the area of a cube. If no height is provided, a height of 12 is used. If no width is provided, a width of 20 and height of 12 are used. It is not possible to provide a height without providing a width.

On lines 7-9, the dimensions length, height, and width are initialized. They are passed to the findArea() function on line 12. The values are computed, and the result is displayed on line 13.

On line 15 findArea() is called again with no value for height. The default value is used and the area of the computed cube is displayed.

On line 18, findArea() is called with neither width nor height. Execution branches off for a third time to line 25. The default values for both are used and the cube's area is displayed.

# Overloading Functions

In C++, more than one function can have the same name as long as there are differences in their arguments, a practice called function overloading. The functions must have different data types for parameters, a different number of parameters, or both. Here are three prototypes for overloaded functions:

```
int store(int, int);
int store(long, long);
int store(long);
```

The store() function is overloaded with three different parameter lists. The first and second differ in the data types and the third differs in the number of parameters.

The parameters the function is called with determine which function will be called.

The return types for overloaded functions do not factor into whether they are different. Several overloaded functions can have the same return type, as in the preceding example, or different types. You can't overload by making the return different, however. The parameter types or number of parameters must differ.

Function overloading also is called function polymorphism.