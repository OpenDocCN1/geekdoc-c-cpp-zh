
## C++11 The New C++11 Smart Pointers

C++11 introduces two new smart pointer classes: `shared_ptr` and `unique_ptr`. The difference between the two is that `shared_ptr` is a reference counted smart pointer, while `unique_ptr` is not reference counted. This means that you can have several `shared_ptr` instances pointing to the same dynamically allocated memory and the memory will only be deallocated when the last `shared_ptr` goes out of scope. For this reason, `shared_ptr` is safer/easier to use compared to `unique_ptr`. Most of the remainder of this section focuses on the `shared_ptr` template.

As a rule of thumb, always store dynamically allocated objects in stack-based instances of `shared_ptr`. For example, consider the following function that blatantly leaks memory by allocating a `Simple` object on the heap and neglecting to release it:

```cpp
void leaky()
{
    Simple* mySimplePtr = new Simple(); // BUG! Memory is never released!
    mySimplePtr->go();
}
```

Using the `shared_ptr` template, the object is still not explicitly deleted; but when the `shared_ptr` instance goes out of scope (at the end of the function) it automatically deallocates the `Simple` object in its destructor:

```cpp
void notleaky()
{
    shared_ptr<Simple> mySimpleSmartPtr(new Simple());
    mySimpleSmartPtr->go();
}
```

You need to include the `<memory>` header file which defines these smart pointer templates. One of the greatest characteristics of smart pointers is that they provide enormous benefit without requiring the user to learn a lot of new syntax. As you can see in the preceding code, the smart pointer can still be dereferenced (using `*` or `->`) just like a standard pointer.

Sometimes you might think that your code is properly deallocating dynamically allocated memory. Unfortunately, it most likely is **not correct** in all situations. Take the following function:

```cpp
void couldBeLeaky()
{
    Simple* mySimplePtr = new Simple();
    mySimplePtr->go();
    delete mySimplePtr;
}
```

The above function dynamically allocates a `Simple` object, uses the object, and then properly calls `delete`. However, you can still have memory leaks in this example! If the `go()` method throws an exception, the call to `delete` will never be executed, causing a memory leak. So, also in this case it is recommended to use smart pointers.

Never assign the result of a memory allocation to a raw pointer. Whether you use new or malloc() or any other memory allocation method, always immediately give the resulting memory pointer to a smart pointer, shared_ptr or unique_ptr.

If you use old C-style arrays, you cannot use shared_ptr to manage their memory. Instead of using the old C-style arrays, you should switch to modern memory safe containers like the std::array, std::vector and so on, or give the C-style array to a unique_ptr which is allowed.

Never use a shared_ptr to manage a pointer to a C-style array. Use unique_ptr to manage the C-style array, or use STL containers instead of C-style arrays.

A shared_ptr can be created in two ways. With the first way, you have to mention the type you want to allocate twice: once as template parameter for shared_ptr and once as parameter to the new operator:

```cpp
shared_ptr<Simple> mySimpleSmartPtr(new Simple());
```

The second syntax is as follows:

```cpp
auto mySimpleSmartPtr = make_shared<Simple>();
```

This syntax uses the auto keyword and uses make_shared(), so you only have to specify the allocated type (Simple) once. If the Simple constructor requires parameters, you put them in between the parentheses of the make_shared() call. In fact, using make_shared() not only requires less typing, but the compiler can also generate more efficient code than using the longer syntax. For example, with Microsoft Visual C++ if you define your shared_ptr with the syntax shown in the following line, VC++ needs to allocate memory for the object and then allocate memory for a so called reference count control block that stores the reference count. The details of the reference count control block are specific to VC++ and are not important for this discussion.

```cpp
shared_ptr<Simple> mySimpleSmartPtr(new Simple());
```

However, by using make_shared() as follows, VC++ optimizes this memory allocation and allocates enough memory for both the object and the reference count control block with a single memory allocation call:

```cpp
auto mySimpleSmartPtr = make_shared<Simple>();
```

By default, shared_ptr will use the standard new and delete operators to allocate and deallocate memory. You can change this behavior as follows:

![](img/54b594caaf7430c479dc1b5dd490a4e6_814_0.png)

```cpp
int* malloc_int(int value)
{
    int* p = (int*)malloc(sizeof(int));
    *p = value;
    return p;
}

int main()
{
    shared_ptr<int> myIntSmartPtr(malloc_int(42), free);
    return 0;
}
```

Code snippet from shared_ptr/shared_ptr_malloc_int.cpp

This will allocate the memory for the integer with malloc_int(), and the shared_ptr will deallocate the memory using the standard free() function. As mentioned earlier, in C++ you should never use malloc() but new instead. However, this feature of shared_ptr is available because it is very useful to manage other resources instead of just memory. For example, it can be used to automatically close a file or network socket or anything when the shared_ptr goes out of scope. The following example uses a shared_ptr to store a file pointer. When the shared_ptr goes out of scope, the file pointer is automatically closed with a call to the CloseFile() function. Remember that C++ has proper object oriented classes to work with files (see Chapter 15). Those classes will already automatically close their files when they go out of scope. This example using the old C fopen() and fclose() functions is just to give a demonstration for what shared_ptr can be used for besides pure memory:

![](img/54b594caaf7430c479dc1b5dd490a4e6_814_1.png)

```cpp
void CloseFile(FILE* filePtr)
{
    if (filePtr == nullptr)
    return;
    fclose(filePtr);
    cout << "File closed." << endl;
}

int main()
{
    shared_ptr<FILE> filePtr(fopen("data.txt", "w"), CloseFile);
    if (filePtr == nullptr)
    {
    cerr << "Error opening file." << endl;
    }
    else
    cout << "File opened." << endl;
    // Use filePtr
    return 0;
}
```

Code snippet from shared_ptr/shared_ptr_file.cpp

Both shared_ptr and unique_ptr support the C++11 move semantics discussed in Chapter 9 to make them very efficient. Because of this, it is also efficient to return a shared_ptr or a unique_ptr from a function. For example, you can write the following function func() and use it as demonstrated in the main() function:

```cpp
// ... definition of Simple not shown for brevity
shared_ptr<Simple> func()
{
    auto ptr = make_shared<Simple>();
    return ptr;
}

int main()
{
    shared_ptr<Simple> mySmartPtr = func();
    return 0;
}
```

Code snippet from shared_ptr/shared_ptr_return_from_function.cpp

This will be efficient because C++11 will automatically call std::move() on the return statement in the func() function, which will trigger the move semantics of the shared_ptr. The same happens if you would use unique_ptr instead of shared_ptr. The unique_ptr does not support the normal copy assignment operator and copy constructor, but it does support the move assignment operator and move constructor, and that is why you can return a unique_ptr from a function. Take the following unique_ptr assignments:

```cpp
unique_ptr<int> p1(new int(42));
unique_ptr<int> p2 = p1; // Error: does not compile
unique_ptr<int> p3 = move(p1); // OK
```

The line defining p2 will not compile because it is trying to use the copy constructor, which is not available for unique_ptr. The definition of p3 is good because std::move() (defined in the <utility> header file, Chapter 9) is used to trigger the move constructor of unique_ptr. After p3 is defined, p1 will be reset to nullptr and you will only be able to access the integer 42 through p3; ownership has been moved from p1 to p3.

There is one more class in C++11 that is related to the shared_ptr template; the weak_ptr. A weak_ptr can contain a reference to memory that is managed by a shared_ptr. The weak_ptr does not own the memory, so the shared_ptr is not prevented from deallocating the memory. A weak_ptr will not destroy the pointed to memory when it goes out of scope; however, it can be used to determine if the memory has been deallocated by the associated shared_ptr or not. The constructor of a weak_ptr requires a shared_ptr or another weak_ptr as argument. To get access to the pointer stored in the weak_ptr you need to convert it to a shared_ptr. There are two ways to do this: Use the lock() method on the weak_ptr instance, which will return a shared_ptr, or create a new shared_ptr instance and give the weak_ptr as argument to the shared_ptr constructor. The weak_ptr is a rather advanced feature of the C++11 smart pointers. It is rarely used and not further discussed in this book, but it is good to know its existence.

## Writing Your Own Smart Pointer Class

It is highly recommended to use the standard shared_ptr or unique_ptr classes. However, sometimes you need some functionality not provided by these standard implementations, or your compiler might not yet support shared_ptr in which case you can implement your own reference-counted smart pointer. This section explains how you can implement your own reference-counted
