```
// modify last two elements
a.back() = 9999999;
a[a.size()-2] = 42;
PRINT_ELEMENTS(a);

// process sum of all elements
cout << "sum: "
     << accumulate(a.begin(), a.end(), 0)
     << endl;

// negate all elements
transform(a.begin(), a.end(),     // source
          a.begin(),            // destination
          negate<int>());       // operation
PRINT_ELEMENTS(a);
}
```

As you can see, you can use the general container interface operations (operator =, size(), and operator []) to manipulate the container directly. Because member functions such as begin() and end() for iterator access are also provided, you can also use different operations that call begin() and end(), such as modifying and nonmodifying algorithms and the auxiliary function PRINT_ELEMENTS(), which is introduced in Section 6.6, page 216.

The output of the program is as follows:

```
11 22 33 44 0 0 0 0 0
11 22 33 44 0 0 0 0 42 9999999
sum: 10000151
-11 -22 -33 -44 0 0 0 0 -42 -9999999
```