The first loop shown in Figure 5-44 shows traditional array and subscript notation:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << sales[x] << " ";
```

The array name (sales) is used with a subscript, x, that takes on the sequence of values from 0 through 6. Each of the seven sales figures is output, preceded by a dollar sign and followed by two spaces.

The second loop in the program shows that the pointer variable p can be used in exactly the same manner as the array name sales:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << *p(x) << " ";
```

The array name sales is a memory address, or constant pointer, and p is a variable pointer that has been initialized to the beginning of the sales array. Both sales and p hold the same memory address, and either can be used with square brackets and a subscript that indicates which value following the memory address should be accessed. In other words, the subscript simply indicates how far away a value is from the starting address of the array.

The third loop shown in the program in Figure 5-44 is written using more complicated syntax:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << *(sales + x) << " ";
```

Although subscript notation is generally easier to understand, the third loop illustrates that if you access the contents (represented by the asterisk) of the address at sales (the beginning address of the array) plus x more integers (either 0, 1, 2, or so on), the result is that you access each succeeding value in the array.

3D The array name sales is a constant address therefore you cannot alter it with a statement such as ++sales (just as you cannot alter a numeric constant with a statement such as +9). However, you can refer to the location sales + 1 as this statement does not attempt to alter sales.

The fourth loop is similar to the third one:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << *(p + x) << " ";
```

This loop displays the contents at the memory address p - 0. Then the contents at the memory address p + 1, and so on. The calculated address p + 0 is the same as the beginning address of the array. The address p - 1 is the same as the address one integer away from the beginning of the array, also known as sp[1], and in this case, also known as salses[1].