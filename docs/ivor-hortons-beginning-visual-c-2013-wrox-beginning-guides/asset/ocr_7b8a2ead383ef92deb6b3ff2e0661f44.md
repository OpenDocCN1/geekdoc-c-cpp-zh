You could also write the loop using the auto keyword:

```
for(auto temperature : temperatures)
{
    sum += temperature;
    ++count;
}
```

The auto keyword tells the compiler to determine the type for the local variable that holds the current value from the array type. The compiler knows that the array elements are of type double, so t will be of type double.

You cannot modify the values of the array elements in the range-based for loop as it is written here. You can only access the element values for use elsewhere. With the loop written as it is, element values are copied to the loop variable. You could access the array elements directly specifying the loop variable as a reference. You learn about references later in this chapter.

> NOTE The C++ library provides the __countif() function that returns the number of elements in an array. You just put the array name between the parentheses. The stdlib header needs to be included to use this function. Many other standard library headers such as iostream include cstdlib. You could calculate the average temperature like this:
> for(auto temperature : temperatures)
> {
>     sum += temperature;
> }
> sum /= __countof(temperatures);
> __countif() is a Microsoft extension and not standard C++.

# Multidimensional Arrays

Arrays with one index are referred to as one-dimensional arrays. You can define an array with more than one index, in which case it is a multidimensional array. Suppose you have a field in which you are growing bean plants in rows of 10, and the field contains 12 rows so there are 120 plants in all. You could define an array to record the weight of beans produced by each plant using the statement:

```
double beans[12][10];
```

This defines the two-dimensional array beans, the first index being the row number, and the second index the plant number within the row. To refer to an element requires two index values. For example, you could set the value of the element reflecting the fifth plant in the third row with the statement:

```
beans[2][4] = 10.7;
```

Remember that index values start from zero, so the row index is 2 and the index for the fifth plant within the row is 4.