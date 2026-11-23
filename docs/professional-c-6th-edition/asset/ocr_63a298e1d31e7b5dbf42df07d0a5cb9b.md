values in a vector. Additionally, the lambda expression captures the callCount variable by reference from its enclosing scope to keep track of the number of times it gets called.

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
int callCount { 0 };
auto evenCount { ranges::count_if(values,
                                  [callCount](int value) {
                                      ++callCount;
                                      return value % 2 == 0;
                                  })};
printIn("There are {} even elements in the vector.", evenCount);
printIn("Lambda was called {} times.", callCount);
```

Chapter 19, “Function Pointers, Function Objects, and Lambda Expressions,” discusses lambda expressions in detail.

# ..Use the Copy-and-Swap Idiom

The copy-and-swap idiom is discussed in detail in Chapter 9. It's an idiom to implement a possibly throwing operation on an object with a strong exception-safety guarantee, that is, all-or-nothing. You simply create a copy of the object, modify that copy (can be a complex algorithm, possibly throwing exceptions), and finally, when no exceptions have been thrown, swap the copy with the original object using a non-throwing swap(). An assignment operator is an example of an operation for which you can use the copy-and-swap idiom. Your assignment operator first makes a local copy of the source object and then swaps this copy with the current object using only a non-throwing swap() implementation.

Here is a concise example of the copy-and-swap idiom used for a copy assignment operator. The class defines a copy constructor, a copy assignment operator, and a swap() member function marked as noexcept.

```
export module copy_and_swap;

export class CopyAndSwap final
{
    public:
    CopyAndSwap() = default;
    ~CopyAndSwap(); // Destructor

    CopyAndSwap(const CopyAndSwap& arc); // Copy constructor
    CopyAndSwap& operator=(const CopyAndSwap& rhs); // Copy assignment operator

    void swap(CopyAndSwap& other) noexcept; // noexcept swap() member function

    private:
    // Private data members...
};
// Standalone noexcept swap() function
export void swap(CopyAndSwap& first, CopyAndSwap& second) noexcept;
```