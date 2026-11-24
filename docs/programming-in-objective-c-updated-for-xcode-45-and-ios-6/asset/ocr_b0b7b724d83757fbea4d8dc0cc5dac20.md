# Functions

Passing an entire array to a function or method is an entirely new ballgame. To pass an array, you need to list only the name of the array without any subscripts, inside the call to the function or method invocation. As an example, if you assume that grade_scores has been declared as an array containing 100 elements, the expression minimum (grade_scores)

passes the entire 100 elements contained in the array grade_scores to the function called minimum. Naturally, the minimum function must be expecting an entire array to be passed as an argument and must make the appropriate formal parameter declaration.

This function finds the minimum integer value in an array containing a specified number of elements:

```
// Function to find the minimum in an array
int minimum (int values[], int numElements)
{
    int    minValue, i;

    minValue = values[0];

    for ( i = 1;  i < numElements;  ++i )
        if ( values[i] < minValue )
            minValue = values[i];

    return (minValue);
}
```

The function minimum is defined to take two arguments: first, the array whose minimum you want to find and, second, the number of elements in the array. The open and close brackets that immediately follow values in the function header inform the Objective-C compiler that values is an array of integers. The compiler doesn't care how large it is.

The formal parameter numElements serves as the upper limit inside the for statement. Thus, the for statement sequences through the array from values[1] through the last element of the array, which is values [numElements - 1].

If a function or method changes the value of an array element, that change is made to the original array that was passed to the function or method. This change remains in effect even after the function or method has completed execution.

The reason an array behaves differently from a simple variable or an array element—whose value that function or method cannot change—is worthy of a bit of explanation. We stated that when a function or method is called, the values passed as arguments are copied into the corresponding formal parameters. This statement is still valid. However, when dealing with arrays, the entire contents of the array are not copied into the formal parameter array. Instead, a pointer is passed indicating where in the computer's memory the array is located. So any changes made to the formal parameter array are actually made to