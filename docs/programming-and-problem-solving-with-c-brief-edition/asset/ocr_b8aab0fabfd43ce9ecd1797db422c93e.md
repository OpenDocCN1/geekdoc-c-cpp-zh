# 11.5 Passing Two-Dimensional Arrays as Arguments

Earlier in the chapter, we said that when one-dimensional arrays are declared as parameters in a function, the size of the array usually is omitted from the square brackets:

```
void SomeFunc(float alpha[], int size)
{
.
.
.
}
```

If you include a size in the brackets, the compiler ignores it. As you learned, the base address of the caller's argument (the memory address of the first array element) is passed to the function. The function works for an argument of any size. Because the function cannot know the size of the caller's array, we either set the size as a constant, pass the size as an argument—as in SomeFunc above—or, better still, bind the array and the number of elements together into a record and pass the record to the function.

When a two-dimensional array is passed as an argument, the base address of the caller's array is again sent to the function. However, you cannot leave off the sizes of both of the array dimensions. You can omit the size of the first dimension (the number of rows), but not the second (the number of columns). Here is the reason.

In the computer's memory, C++ stores two-dimensional arrays in row order. Thinking of memory as one long line of memory cells, the first row of the array is followed by the second row, which is followed by the third, and so on (see FIGURE 11.12).

![](bbox=[0.42, 0.53, 0.72, 0.92])

FIGURE 11.12 Memory Layout for a Two-Row by Four-Column Array