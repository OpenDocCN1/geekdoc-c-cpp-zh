memory location will also cause problems when
the destructors for the two objects try to
deallocate the same memory (that is why the
destructor code in the above class is commented
out). In general, classes with pointer members
will not behave correctly under the default copy
constructor provided by the compiler. They must
be provided with a copy constructor written by
the programmer.

# Programmer-Defined Copy Constructors

A programmer can define a copy constructor for a
class. A programmer-defined copy constructor
must have a single parameter that is a reference
to the same class. Thus in the case of the
previous example, the prototype for the copy
constructor would be

```
NumberArray::NumberArray(const NumberArray &obj)
```

This copy constructor avoids the problems of the
default copy constructor by allocating separate
memory for the pointer of the new object before
doing the copy:

```
NumberArray::NumberArray(const NumberArray &obj)
{
    arraySize = obj.arraySize;
    aPtr = new double[arraySize];
    for(int index = 0; index < arraySize; index++)
        aPtr[index] = obj.aPtr[index];
}
```

Program 11-8 demonstrates the use of the
NumberArray class modified to have a copy
constructor. The class declaration is in the
NumberArray.h file, with the implementations of
its member functions being given in
NumberArray.cpp.

Program 11-8: