The arguments of the `fwrite` function are, in the order given on line 14, the pointer `data + 500` to the first element we want to write; the variable `bytes` representing the length in bytes of the elements we want to write; the variable `num`, here set equal to 100, indicating how many these elements are; and finally, the file pointer `fp`. The variables `bytes` and `num`, of the integer type in Listing 6.13, are actually interpreted by the `fwrite` function as a result of the `sizeof` operator. This means that the `fwrite` function writes `bytes * num` bytes starting from the position specified by the pointer included as a first argument. The `fwrite` function returns the number of elements actually written in the file, thus allowing to check whether the writing operation was successful. In Listing 6.13 this value is assigned to the variable `n`. Reading a binary file occurs in an analogous way, as given in the code fragment in Listing 6.14. The arguments of the `fread` function have the same meaning as in Listing 6.13.

```
...omitted code
fp = fopen("random.bin","rb");
bytes = sizeof(double);
num = 50;
n = fread(data, bytes, num, fp);
for (i = 0; i < n; i++) {
    printf("data[%d] = %f\n", i, data[i]);
}
```

# Listing 6.14 Reading binary files.

After line 5 the array `data` contains 50 values read from the file `random.bin`. Therefore, the program can operate on them, by printing their elements for example. In this case, the integer variable `n` contains the effective number of elements read from the file. In case the function encounters the end of the file, `EOF`, before having completed the reading, this number can be less than the array actual number of elements. This number can also be equal to zero, if the file is empty, or negative, in case a reading error occurred.