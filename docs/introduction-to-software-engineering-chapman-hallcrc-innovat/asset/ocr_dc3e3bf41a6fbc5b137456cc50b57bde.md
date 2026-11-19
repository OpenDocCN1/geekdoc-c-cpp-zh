```
{
cout << a.real << " + " << a.imag << "i" << endl;
return stream;
}
```

```
main()
{
Complex z1, z2;
float x1, x2,y1,y2;
cout << "Enter the real and imaginary parts of "
<< "the first complex number" << endl;
cin >> x1 >> y1;
cout << "Enter the real and imaginary parts of "
<< "the second complex number" << endl;
cin >> x2 >> y2;
z1.real = x1;
z1.imag = y1;
z2.real = x2;
z2.imag = y2;
z1.print();
z2.print();
cout << z1 << endl;
cout << z2 << endl;
z2 = z1 + z2;
cout << z2;
}
```

Three functions are presented for testing purposes. The member function print() is included to make sure that different functions work correctly. It is much more difficult to find errors if the I/O functions do not work properly unless a debugger is available. The output function call corresponding to this function's definition would have been

```
z2.print(z2);
```

The functions realpart() and imagpart() were also used for testing the program. Some testing was done using the default conversions of predefined arithmetic arguments in C++.

# 6.6 TESTING OBJECTS WITH INHERITANCE

The availability of inheritance causes special testing problems for programs in C++ or other languages that support inheritance. One issue is what needs to be tested in a derived class (assuming that the base class was sufficiently tested). Clearly, testing a derived class requires complete knowledge of the base class from which it was derived.