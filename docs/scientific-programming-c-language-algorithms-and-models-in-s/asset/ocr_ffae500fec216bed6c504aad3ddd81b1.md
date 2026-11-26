In either way, the value passed to the function is *always* the value of the pointer to the array. The first expression, `f(int data[10])`, clearly shows that the argument of the function is an array, but the nature of the value passed to `f` is misleading. Moreover, the length of the array `data` is *not* passed to the function `f`, even if it explicitly appears as a parameter. In the second case, the parameter is a pointer to an integer with the name `data`. There is no explicit indications that it is a pointer to an array. Also in this way the function `f` does not know the current length of the array `data`. The third expression clearly indicates that the argument of `f` is an array because of the square brackets `[]`. The length of the array is again not indicated though. Thus, an array can be passed to a function as a formal parameter in various syntactical forms. However, in practice the mechanism *always* consists in passing to the function the current value of the pointer to the array. The information on the current length of the array is never implicitly transmitted. If this information is required (which is often the case) it needs to be communicated explicitly by means of an additional parameter.

```
void bubblesort(int data[], int n) {
    int i, temp, *pd;
    for (i = 0; i < n - 1; ++) {
        for (pd = data + n - 1; pd > data + i; pd--) {
            if (*(pd - 1) > *pd) {
                temp = *(pd - 1);
                *(pd - 1) = *pd;
                *pd = temp;
            }
        }
    }
}
```

Listing 7.7 The Bubblesort function.

Let us consider a more realistic case of a function sorting an array, of integers for example, with the Bubblesort algorithm to Section 5.2.1. The function may have two input parameters: the array to be sorted, passed via its pointer; and the number of elements to be sorted, which should be equal to or less than the array length declared in the calling function. The function returns the sorted array without explicitly returning any value. Instead, it directly sorts the array by operating on the pointers to its elements. The function code is shown in Listing 7.7.