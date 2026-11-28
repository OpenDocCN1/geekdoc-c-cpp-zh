# Program 10-10 (continued)

```
15 while (numPtr < &set[SIZE-1])
16 {
17 // Advance numPtr to the next element
18 numPtr++;
19 // Display the value pointed to by numPtr
20 cout << *numPtr << " ";
21 }
22
23 // Display the numbers in reverse order
24 cout << "\nThe numbers in set backwards are:\n";
25 cout << *numPtr << " "; // Display last element
26 while (numPtr > set)
27 {
28 // Move backward to the previous element
29 numPtr--;
30 // Display the value pointed to by numPtr
31 cout << *numPtr << " ";
32 }
33 return 0;
34 }
```

# Program Output

```
The numbers in set are:
5 10 15 20 25 30 35 40
The numbers in set backwards are:
40 35 30 25 20 15 10 5
```

Most comparisons involving pointers compare a pointer to 0 ( NULL ) to determine whether the pointer points to a legitimate address. For example, assuming that ptrToInt has been defined as a pointer to int, the code

```
if (ptrToInt != 0)
    cout << *ptrToInt;
else
    cout << "null pointer";
```

prints the integer pointed to by the pointer only after checking that the pointer is not 0. Many programmers, when checking to see if the value of a pointer such as ptrToInt is different from 0, omit the comparison to 0 and simply write

```
if (ptrToInt)
    cout << *ptrToInt;
else
    cout << "null pointer";
```

The two ways of writing the test turn out to be equivalent because when

```
ptrToInt != 0
```

is true, the value ptrToInt is nonzero, and nonzero values are interpreted as being true. This means that the expressions ptrToInt != 0 and ptrToInt have the same truth value.