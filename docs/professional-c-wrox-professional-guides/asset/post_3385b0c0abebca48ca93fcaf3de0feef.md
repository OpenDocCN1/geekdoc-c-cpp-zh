
```
int* mArray;
};
```

Code snippet from MyIntArray\MyIntArray.cpp

The implementation is pretty straightforward. Note that error checking is omitted to keep the example compact.

![](img/54b594caaf7430c479dc1b5dd490a4e6_394_0.png)

```cpp
MyArray::MyArray(size_t size) : mSize(size), mArray(nullptr)
{
    mArray = new int[size];
}

MyArray::~MyArray()
{
    if (mArray)
    {
        delete [] mArray;
        mArray = nullptr;
    }
}

size_t MyArray::getSize() const
{
    return mSize;
}

int& MyArray::at(size_t index) throw(out_of_range)
{
    if (index >= 0 && index < getSize())
        return mArray[index];
    else
        throw out_of_range("MyArray::at: Index out of range.");
}
```

Code snippet from MyIntArray\MyIntArray.cpp

The class defines a constructor that accepts the size of the wrapped array. The constructor allocates the memory for the array while the destructor frees the memory. The getSize() method allows you to query the size of the wrapped array. The class also includes an at() method to give you access to elements of the wrapped array. Note that the at() method returns a reference, so it can also be used to assign values to array elements like in the following example:

![](img/54b594caaf7430c479dc1b5dd490a4e6_394_1.png)

```cpp
MyArray arr(10);
cout << "Array size: " << arr.getSize() << endl;
arr.at(3) = 42;
cout << "arr[3] = " << arr.at(3) << endl;
try
{
    arr.at(10) = 3;
}
catch (const exception& e)
{
    cout << "Caught exception: " << e.what() << endl;
}
```

Code snippet from MyIntArray\MyIntArray.cpp

Now that you have this class, what would you do when you need to wrap an array of type double, or float or maybe even std::string? One possible solution would be to copy/paste the preceding code and edit it so that the type name is changed to type double, float, or whichever type you need. By now you should immediately think that this cannot be the best solution to this problem and you are right. Templates allow you to solve exactly this problem without writing any new classes. The only thing you need to do is rewrite the preceding class a little so that it becomes a generic template class that you will be able to use with any type you want. What you have to do is specify that the type of the objects is also a parameter to the specification. This is done with a special syntax. Only a few small changes are required, as shown in the following new class definition. Note also that templates require you to put the implementation of the methods in the header file itself, because the compiler needs to know the complete definition, including the definition of methods before it can create an instance of the template. Putting implementations in header files is only acceptable with templates. In all other cases, it’s highly recommended to put implementation details in source files, not in header files. Chapters 19 and 20 will go much deeper into all the details about templates.

![](img/54b594caaf7430c479dc1b5dd490a4e6_395_0.png)

```cpp
#include <stdexcept>
template <typename T>
class MyArray
{
public:
    MyArray(size_t size) : mSize(size), mArray(nullptr)
    {
        mArray = new T[size];
    }
    virtual ~MyArray()
    {
        if (mArray) {
            delete [] mArray;
            mArray = nullptr;
        }
    }
    size_t getSize() const { return mSize; }
    T& at(size_t index) throw(std::out_of_range)
    {
        if (index >= 0 && index < getSize())
            return mArray[index];
        else
            throw std::out_of_range("MyArray::at: Index out of range.");
    }
protected:
    size_t mSize;
    T* mArray;
};
```

As you can see in the preceding code, instead of using a specific type such as int, an unspecified type T is used everywhere. Before the class keyword, it is stated that this is a template class that accepts just one type, T. You can use any name you want for T, as long as it is not an existing keyword or type.

This generic fixed sized array template class can be used as follows:

![](img/54b594caaf7430c479dc1b5dd490a4e6_396_0.png)

```cpp
// Wrap an int array
MyArray<int> arrInt(10);
cout << "Array size: " << arrInt.getSize() << endl;
cout << "arr[3] = " << arrInt[3] << endl;
try {
    arrInt.at(10) = 3;
} catch (const exception& e) {
    cout << "Caught exception: " << e.what() << endl;
}

// Wrap a std::string array
MyArray<string> arrString(5);
cout << "Array size: " << arrString.getSize() << endl;
arrString.at(3) = "This is a test";
cout << "arr[3] = " << arrString.at(3) << endl;
try {
    arrString.at(10) = 3;
} catch (const exception& e) {
    cout << "Caught exception: " << e.what() << endl;
}
```

Code snippet from TemplateIntroduction/TemplateIntroductionTest.cpp

The example code first runs a number of tests on an array of type int, which is created as follows:

```cpp
MyArray<int> arrInt(10);
```

With the preceding line, the compiler will instantiate a version of the MyArray class where T is substituted by int. Basically, the compiler will copy all the code for the MyArray class and replace every T with int.

After that, the example runs the same number of tests but on an array with elements of type std::string, which is created as follows:

```cpp
MyArray<string> arrString(5);
```

With this line, the compiler will create a second copy of the MyArray code and will replace every T with string.

As you can see, the template parameter between the angled brackets is different. Other than that, using the two arrays is completely the same, independent of the type of the array elements. The output of the preceding example is as follows:

```cpp
Array size: 10
arr[3] = 42
Caught exception: 'MyArray::at: Index out of range.'
Array size: 5
arr[3] = This is a test
Caught exception: 'MyArray::at: Index out of range.'
```

## Use of Operator Overloading

Operator overloading is used extensively by the C++ standard library, including the STL. Chapter 7 has a whole section devoted to operator overloading. Make sure you read that section and understand it before tackling this and subsequent chapters. In addition, Chapter 18 presents much more detail on the subject of operator overloading, but those details are not required to understand the following chapters.

## OVERVIEW OF THE C++ STANDARD LIBRARY

This section introduces the various components of the standard library from a design perspective. You will learn what facilities are available for you to use, but you will not learn the coding details. Those details are covered in other chapters throughout the book.

Note that the following overview is not comprehensive. Some details are introduced later in the book where they are more appropriate, and some details are omitted entirely. The standard library is too extensive to cover in its entirety in a general C++ book; there are books with over 800 pages that cover only the standard library.

## Strings

C++ provides a built-in string class. Although you may still use C-style strings of character arrays, the C++ string class is superior in almost every way. It handles the memory management; provides some bounds checking, assignment semantics, and comparisons; and supports manipulations such as concatenation, substring extraction, and substring or character replacement.

![](img/54b594caaf7430c479dc1b5dd490a4e6_397_0.png)

In case you missed it, Chapter 1 briefly reviews the string class functionality, and Chapter 14 provides all the details.

## I/O Streams

C++ introduces a new model for input and output using streams. The C++ library provides routines for reading and writing built-in types from and to files, console/keyboard, and strings. C++ also provides the facilities for coding your own routines for reading and writing your own objects. Chapter 1 reviews the basics of I/O streams. Chapter 15 provides the details of streams.

## Localization

C++ also provides support for *localization*. These features allow you to write programs that work with different languages, character formats, and number formats. Chapter 14 discusses localization.

## Smart Pointers

One of the problems faced in doing robust programming is knowing when to delete an object. There are several failures that can happen. A first problem is not deleting the object at all (failing to free the storage). This is known as *memory leaks*, where objects accumulate and take up space but are not used. Another problem is where someone deletes the storage but others are still pointing to that storage, resulting in pointers to storage which is either no longer in use or has been reallocated for another purpose. This is known as *dangling pointers*. One more problem is when one piece of code frees the storage, and another piece of code attempts to free the same storage. This is known as *double-freeing*. All of these tend to result in program failures of some sort. Some failures are readily detected, others simply cause the program to produce erroneous results. Most of these errors are difficult to discover and repair.

C++11 introduces two new concepts, the `unique_ptr` and the `shared_ptr`, which attempt to address these problems.

The `unique_ptr` is analogous to an ordinary pointer, except that it will automatically free the memory or resource when the `unique_ptr` goes out of scope or is deleted. One advantage of the `unique_ptr` is that it simplifies coding where storage must be freed when an exception is taken. When the variable leaves its scope, the storage is automatically freed.

`shared_ptr` allows for distributed "ownership" of the data. Each time a `shared_ptr` is assigned, a reference count is incremented indicating there is one more "owner" of the data. When a `shared_ptr` goes out of scope, the reference count is decremented. When the reference count goes to zero it means there is no longer any owner of the data, and the object referenced by the pointer is freed.

Before C++11, the functionality of `unique_ptr` was handled by a type called `auto_ptr`, which is now deprecated and should not be used anymore. There was no equivalent to `shared_ptr` in the earlier STL, although many third-party libraries (for example Boost) did provide this capability.

> If your compiler supports the new C++11 `unique_ptr` and `shared_ptr`, it is highly recommended to use them instead of the deprecated `auto_ptr`.

Chapter 21 discusses smart pointers in more detail.

## Exceptions

The C++ language supports exceptions, which allow functions or methods to pass errors of various types up to calling functions or methods. The C++ standard library provides a class hierarchy of exceptions that you can use in your program as is, or that you can subclass to create your own exception types. Chapter 10 covers the details of exceptions and the standard exception classes.
