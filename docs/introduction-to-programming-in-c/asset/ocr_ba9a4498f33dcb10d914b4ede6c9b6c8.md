```
void testThenSwap (int&, int&); // function prototype

int main () {
int p,q;
cout << "Enter two integers, hitting <Enter> after each." << endl;
cin >> p >> q;
if ((!cin.eof()) && cin.good())
{ testThenSwap (p, q); // call to function with actual parameters
cout << "Integers in ascending order are " << p << " " << q
<< endl;
}
else
cout << "Insufficient or invalid integers entered." << endl;
cout << "Program terminating" << endl;
return EXIT_SUCCESS;
}
void testThenSwap ( int& a, int& b ) // function header with formal parameters
{ if ( a > b ) {
int temp = a;
a = b;
b = temp;
}
}
```

In the two examples above, the two swapping functions modify the data in the calling program's address space. However, it may not always be desirable to allow such modifications. In a situation where the called function is given access to the address space of the calling program, it is sometimes important that the called function does not modify the data in the address space of the calling program. In such a case, parameters that contain references to data in the caller's address space must be restrained from modifying those values if it is logically possible that the function is able to do so. This restraint is imposed by the use of the qualifier const in the formal parameter list. The const qualifier applied to a formal parameter is an additional modality that has to be accounted for when the compiler determines the signature of a function.