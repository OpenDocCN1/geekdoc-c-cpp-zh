For example, suppose that the memory is successfully freed, that mWidth and mHeight are properly set, but that an exception is thrown in the loop that is allocating the memory. When that happens, execution of the remainder of the method is skipped, and the method is exited. Now the Spreadsheet instance is corrupt; its mWidth and mHeight data members state a certain size, but the mCells data member does not have the right amount of memory. Basically, this code is not exception safe!

What we need is an all-or-nothing mechanism; either everything succeeds, or the this object remains untouched. To implement such an exception-safe assignment operator, the copy-and-swap idiom is recommended. For this, a non-member swap() function is implemented as a friend of the Spreadsheet class. Instead of a non-member swap() function, you could also add a swap() method to the class. However, it's recommended practice to implement swap() as a non-member function, so that it can also be used by various Standard Library algorithms. Here is the definition of the Spreadsheet class with an assignment operator and the swap() function:

```
class Spreadsheet
{
public:
    Spreadsheet& operator=(const Spreadsheet& rhs);
    friend void swap(Spreadsheet& first, Spreadsheet& second) noexcept;
    // Code omitted for brevity
};
```

A requirement for implementing the exception-safe copy-and-swap idiom is that the swap() function never throws any exceptions, so it is marked as noexcept. The implementation of the swap() function swaps each data member using the std::swap() utility function provided by the Standard Library in the <utility> header file:

```
void swap(Spreadsheet& first, Spreadsheet& second) noexcept
{
    using std::swap;
    swap(first.mWidth, second.mWidth);
    swap(first.mHeight, second.mHeight);
    swap(first.mCells, second.mCells);
}
```

Now that we have this exception-safe swap() function, it can be used to implement the assignment operator:

```
Spreadsheet& Spreadsheet::operator=(const Spreadsheet& rhs)
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }
    Spreadsheet temp(rhs); // Do all the work in a temporary instance
    swap(*this, temp); // Commit the work with only non-throwing operations
    return *this;
}
```

The implementation uses the copy-and-swap idiom. For efficiency, but sometimes also for correctness, the first line of code in an assignment operator usually checks for self-assignment.