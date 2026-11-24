+   - When defining a function that returns an `int`, define it as such.
+   - When defining a function that doesn't return a value, define it as `void`.
+   - The compiler converts your arguments to agree with the ones the function expects only if you have previously defined or declared the function.

To be safe, declare all functions in your program, even if they are defined before they are called. (You might decide later to move them somewhere else in your file or even to another file.) A good strategy is to put your function declarations inside a header file and then just import that file into your modules.

Functions are `external` by default. That is, the default scope for a function is that it can be called by any functions or methods contained in any files that are linked with the function. You can limit the scope of a function by making it `static`. You do this by placing the keyword `static` in front of the function declaration, as shown here:

Click here to view code image

```
static int gcd (int u, int v)
{
    ...
}
```

A static function can be called only by other functions or methods that appear in the same file that contains the function's definition.

# Functions, Methods, and Arrays

To pass a single array element to a function or method, you specify the array element as an argument in the normal fashion. So if you had a `squareRoot` function to calculate square roots and wanted to take the square root of `averages[i]` and assign the result to a variable called `sq_root_result`, a statement such as this one would work:

Click here to view code image

```
sq_root_result = squareRoot (averages[i]);
```

Passing an entire array to a function or method is an entirely new ballgame. To pass an array, you need to list only the name of the array, without any subscripts, inside the call to the function or method invocation. For example, if you assume that `grade_scores` has been declared as an array containing 100 elements, the expression

```
minimum (grade_scores)
```

passes the entire 100 elements contained in the array `grade_scores` to the function called `minimum`. Naturally, the `minimum` function must be expecting an entire array to be passed as an argument and must make the appropriate formal parameter declaration.

This function finds the minimum integer value in an array containing a specified number of elements:

Click here to view code image

```
// Function to find the minimum in an array
int minimum (int values[], int numElements)
{
    int minValue, i;
```