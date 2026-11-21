based object. That is, there is no way for the UPNnumber constructor to detect that the following controls are different:

```
NonNegativeUPNumber *n1 =
    new NonNegativeUPNumber;    // on heap
NonNegativeUPNumber n2;         // not on heap
```

But perhaps you don't believe me. Perhaps you think you can play games with the interaction among the new operator, operator new and the constructor that the new operator calls (see Item 8). Perhaps you think you can outsmart them all by modifying UPNnumber as follows:

```
class UPNNumber {
public:
    // exception to throw if a non-heap object is created
    class HeapConstraintViolation {};
    static void * operator new(size_t size);
    UPNNumber();
    ...
}
private:
    static bool onTheHeap;      // inside ctors, whether
                                // the object being
                                // constructed is on heap
    ...
};

// obligatory definition of class static
// bool UPNNumber::onTheHeap = false;
void *UPNNumber::operator new(size_t size)
{
    onTheHeap = true;
    return ::operator new(size);
}

UPNNumber::UPNNumber()
{
    if (!onTheHeap) {
        throw HeapConstraintViolation();
    }
    proceed with normal construction here;
    onTheHeap = false;          // clear flag for next obj.
}
```

There's nothing deep going on here. The idea is to take advantage of the fact that when an object is allocated on the heap, operator new is called to allocate the raw memory, then a constructor is called to initialize an object in that memory. In particular, operator new sets onTheHeap to true, and each constructor checks onTheHeap to see if the raw memory of the object being constructed was allocated by op-