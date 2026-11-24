```
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int arraySum (int array[], int n);
        int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 } ;
        NSLog (@"The sum is %i", arraySum (values, 10));
    }
    return 0;
}
```

# Program 13.15 Output

The sum is 21

Inside the arraySum function, the integer pointer arrayEnd is defined and set pointing immediately after the last element of array. A for loop is then set up to sequence through the elements of array; then the value of ptr is set to point to the beginning of array when the loop is entered. Each time through the loop, the element of array that ptr points to is added into sum. The for loop then increments the value of ptr to set it to point to the next element in array. When ptr points past the end of array, the for loop is exited and the value of sum is returned to the caller.

# Is It an Array, or Is It a Pointer?

To pass an array to a function, you simply specify the name of the array, as you did previously with the call to the arraySum function. But we also mentioned in this section that to produce a pointer to an array, you need only specify the name of the array. This implies that in the call to the arraySum function, a pointer to the array values was passed to the function. This is precisely the case and explains why you can change the elements of an array from within a function.

But if a pointer to the array is passed to the function, why isn’t the formal parameter inside the function declared to be a pointer? In other words, in the declaration of array in the arraySum function, why isn’t this declaration used?

```
int *array;
```

Shouldn’t all references to an array from within a function be made using pointer variables?

To answer these questions, we must first reiterate what we have already said about pointers and arrays. We mentioned that if valuesPtr points to the same type of element as contained in an array called values, the expression *(valuesPtr + i) is an equivalent to the expression values[i], assuming that valuesPtr has been set to point to the beginning of values. What follows from this is that you can also use the expression *(values + i) to reference the ith element of the array values—and, in general, if x is an array of any type, the expression x[i] can always be equivalently expressed in Objective-C as *(x + i).

As you can see, pointers and arrays are intimately related in Objective-C, which is why you can declare array to be of type “array of ints” inside the arraySum function or to be of type “pointer to int.” Either declaration works fine in the preceding program. Try it and see.

If you will be using index numbers to reference the elements of an array, declare the corresponding formal parameter to be an array. This more correctly reflects the function’s use of the array. Similarly,