the string need to be passed to that Heap memory. If the pointer is not tested, an attempt to assign data to the anticipated memory may cause a run-time program failure because the Heap memory resource may be exhausted. The full method definition is shown below.

```
Astring::Astring ( char* strg )
{ if ( aPtr = new char [strlen(strg) + 1])
    strcpy ( aPtr, strg );
else
{ cout << "Insufficient virtual memory" << endl;
    exit (1);
}
}
```

In the overload constructor, we see that two functions from the <estring> library are called. The first is strlen. This function accepts as a parameter a pointer to the string to be examined and then it counts the non-null characters that reside in the string. Thereafter, we add 1 to that count when using the new operator so that the second function, strcpy, will be provided enough Heap memory to move the string to its new location and to terminate it with a null character. Note that the new operator allocates space for an array of characters. The results of executing the overload constructor will also be tested by the invoker when it invokes the getPointerToString method.

The copy constructor of this class produces a new Astring object given a previously existing Astring object to serve as a parameter. There are two possible versions of the copy constructor, but only one copy constructor is allowed in the definition of a class. The programmer will need to decide which version is suitable for the application.