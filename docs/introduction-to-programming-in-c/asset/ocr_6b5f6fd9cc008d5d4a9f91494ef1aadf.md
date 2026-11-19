```
{ testAndSwap (x, x+1); // call to function with "actual"
// parameter list containing two
// addresses
cout << "Integers in ascending order are "
<< x[0] << " and " << x[1] << endl;
}
else
cout << "Insufficient or invalid integers entered." << endl;
cout << "Program terminating" << endl;
return EXIT_SUCCESS;
}
```

```
void testAndSwap (int* a, int* b) { // function header with full
// formal parameter list
if (*a > *b)
{int temp = *a;
*a = *b;
*b = temp;
}
}
```

The return-type of the testAndSwap function is void, which means that it does not send a return value to the caller. However, there are many cases in which a similar function will return a status value to the calling program. With regard to its parameters, by using dereferencing, the function is able to reach into the address space of the calling program to manipulate the caller's data.This example uses the older form of address management which is known as dereferencing.

Looking closely at the parameters of the testAndSwap function, we see that they give no indication that the two actual parameters need to be adjacent in the address space of the calling function. The parameters are simply pointers to two int variables in the caller. The testAndSwap function can be rewritten to take advantage of the fact that its inputs are two adjacent elements of an array. Because the first parameter points to the first element under testing to be swapped, we can add 1 to the pointer to the first element to arrive at