Look closely at the showValues prototype in line 5 and function header in line 22. In both cases a pair of braces follows the first parameter name. This lets the program know that this parameter accepts the address of an array. If the function prototype had not used parameter names, it would have looked like this:

```
void showValues(int [], int);
```

This would still have indicated that the first showValues parameter receives the address of an integer array and the second parameter receives a single integer value.

Look also at how the showValues function is called in line 13 of the program with the following statement:

```
showValues(collection, ARRAY_SIZE);
```

The first argument is the name of the array being passed to the function. Remember, in C++ the name of an array without brackets and a subscript is actually the beginning address of the array. In this function call, the address of the collection array is being passed to the function. The second argument is the size of the array.

In the showValues function, the beginning address of the collection array is copied into the nums parameter variable. The nums variable is then used to reference the collection array. Figure 8-13 illustrates the relationship between the collection array and the nums parameter variable. When nums[0] is displayed, it is actually the contents of collection[0] that appears on the screen.

# Figure 8-13

![](bbox=[0.24, 0.545, 0.735, 0.675])

> **NOTE:** Although nums is not a reference variable, it works like one.

The nums parameter variable in the showValues function can accept the address of any integer array and can use it to reference that array. So, we can use the showValues function to display the contents of any integer array by passing the name of the array and its size as arguments. Program 8-16 uses this function to display the contents of two different arrays. Notice that they do not have to be the same size. Notice also the use of the typedef statement in this program. It makes the name arrayType an alias for an array of integers. This name is then used in the showValues prototype and function heder, instead of using int[], to indicate that the first parameter receives the starting address of an int array.