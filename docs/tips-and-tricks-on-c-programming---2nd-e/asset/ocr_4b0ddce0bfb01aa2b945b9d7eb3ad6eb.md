# Explanation

We can get the extra element by subtracting the summation of the elements of first array from the summation of the elements of second array.

Here find_extra is a function receiving 3 parameters, two here are arrays and the 3rd one is the number of elements present in the 2nd array. Here n2 represents the number of elements present in 2nd (second) array. This means the 1st array contains n2+1 number of elements. In order to find the extra element present in the 1st array, we compute the summation of the elements of the 2nd array and subtract it from the summation of the elements of the 1st array.

As the loop will continue for n2 times, sum2 will contain summation of n2 number of elements present in the second array where as sum1 also contains summation of n2 number of elements but not of the all elements as it has n2+1 number of elements. Now in the return statement before subtracting sum2 from sum1, we add arr1[i] (i.e the last element present in first array) to make it the summation of all the elements.

The same logic is implemented in the next solution but this time its coded into the main function.

# P. 16. Write a program to display “Hello” without any semicolon.

# Solution

```
main()
{
    while(!printf("Hello"))
    {
    }
}
```