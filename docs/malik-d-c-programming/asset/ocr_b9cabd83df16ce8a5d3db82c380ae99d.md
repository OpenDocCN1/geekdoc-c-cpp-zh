```
29. a. void two::setData(int a, int b, int c)
    {
        one::setData(a, b);
        z = c;
    }
b. void two::print() const
    {
        one::print();
        cout << z << endl;
    }
```

# Chapter 12

+   1. a. false; b. false; c. false; d. true; e. false; f. true; g. false; h. false; i. true; j. false; k. true; l. true; m. false; n. true; o. true; p. false

+   3. a. To create a pointer in the variable declaration, operator * is placed between the data type and the variable name. For example the statement int *p; declares p to be a pointer of type int.
+   b. To dereference a pointer in an expression, the operator * is placed to the left of the pointer. For example, if p is a pointer of type int, the expression cout << *p << endl; outputs the data stored in the memory space to which p points.

+   5. *numPtr gives the address of the memory location to which numPtr points, while &numPtr gives the address of numPtr.

+   7. numPtr = &num;
+   (*numPtr)++;

+   9. 37 37 28

+   11. 34 27

+   13. 90.00 86.00 88.00

+   15. In Line 6, the operator delete deallocates the memory space to which nextPtr points. So the expression *nextPtr, in Line 9, does not have a valid value.

+   17. 12 8 7 25 16 24 36

+   19. numPtr = 1058 and gpaPtr = 2024

+   21. The operator delete deallocates the memory space to which a pointer points.

+   23. a. num = new int[10];
+   b. for (int j = 0; j < 10; j++)
+   c. cin >> num[j];
+   delete [] num;

+   25. Because at compile time dynamic arrays have no first and last elements, so the functions begin and end cannot be called on dynamic arrays.

+   27. In a shallow copy of data, two or more pointers point to the same memory space. In a deep copy of data, each pointer has its own copy of the data.

+   29. myList: 3 4 6 9 13 yourList: 7 8 10 13 17 10 6 3 1 0