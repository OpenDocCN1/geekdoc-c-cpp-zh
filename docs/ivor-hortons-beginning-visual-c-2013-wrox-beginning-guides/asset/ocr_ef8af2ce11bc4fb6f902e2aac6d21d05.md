+   weak_ptr<T> stores a pointer that is linked to a shared_ptr. A weak_ptr<T> does not increment or decrement the reference count of the linked shared_ptr so it does not prevent the object from being destroyed and its memory released when the last shared_ptr referencing it is destroyed.

The reference count for a shared_ptr<T> pointing to a given object, obj, is incremented each time a new one is created and is decremented each time one of the shared_ptr<T> objects is destroyed. When the last shared_ptr<T> object pointing to obj is destroyed, obj will also be destroyed.

It is possible to inadvertently create reference cycles with shared_ptr objects. Conceptually a reference cycle is where a shared_ptr object, pA, points to another shared_ptr object pB, and pB points to pA. With this situation, neither can be destroyed. In practice this occurs in a way that is a lot more complicated. weak_ptr objects are designed to avoid the problem of reference cycles. By using weak_ptr objects to point to an object that is single shared_ptr object points to, you avoid reference cycles. When the single shared_ptr object is destroyed, the object pointed to is also destroyed. Any weak_ptr objects associated with the shared_ptr will then not point to anything.

# Using unique_ptr Objects

A unique_ptr object stores a pointer uniquely. No other unique_ptr object can contain the same address so the object pointed to is effectively owned by the unique_ptr object. When the unique_ptr object is destroyed, the object to which it points is destroyed too.

You can create and initialize a smart pointer like this:

```
unique_ptr<CBox> pBox { new CBox {2,2,2} };
```

pBox will behave just like any ordinary pointer and you can use it in the same way to call public member functions for the CBox object. The big difference is that you no longer have to worry about deleting the CBox object from the heap.

Here's a version of some code that you saw back in Chapter 5, modified to use a unique_ptr:

```
#include <iostream>
#include <memory>

std::unique_ptr<double> treble(double); // Function prototype

int main()
{
    double num {5.0};
    std::unique_ptr<double> ptr {};
    ptr = treble(num);
    std::cout << "Three times num = " << 3.0*num << std::endl;
    std::cout << "Result = " << *ptr << std::endl;
}

std::unique_ptr<double> treble(double data)
{
    std::unique_ptr<double> result {new double {}};
    *result = 3.0*data;
    return result;
}
```