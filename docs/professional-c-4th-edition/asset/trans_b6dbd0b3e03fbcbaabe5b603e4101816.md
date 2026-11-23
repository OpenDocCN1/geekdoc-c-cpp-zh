

bool operator<(const SpreadsheetCell lhs, const SpreadsheetCell rhs);

Here is the definition of operator==. The others are very similar.

```
bool operator==(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs)
{
    return (lhs.getValue() == rhs.getValue());
}
```

> NOTE The preceding overloaded comparison operators are using getValue(), which returns a double. Most of the time, performing equality or inequality tests on floating point values is not a good idea. You should use an epsilon test, but that falls outside the scope of this book.

In classes with more data members, it might be painful to compare each data member. However, once you've implemented >= and <, you can write the rest of the comparison operators in terms of those two. For example, here is a definition of operator> that uses operator<:

```
bool operator>(const SpreadsheetCell& lhs, const SpreadsheetCell& rhs)
{
    return !(lhs < rhs);
}
```

You can use these operators to compare SpreadsheetCells to other SpreadsheetCells, and also to doubles and ints:

```
if (myCell > aThirdCell || myCell < 10) {
    cout << myCell.getValue() << endl;
}
```

## Building Types with Operator Overloading

Many people find the syntax of operator overloading tricky and confusing, at least at first. The irony is that it's supposed to make things simpler. As you've discovered, that doesn't mean simpler for the person writing the class, but simpler for the person using the class. The point is to make your new classes as similar as possible to built-in types such as int and double; it's easier to add objects using + than to remember whether the method name you should call is add() or sum().

> NOTE Provide operator overloading as a service to clients of your class.

At this point, you might be wondering exactly which operators you can overload. The answer is almost all of them—even some you've never heard of. You have actually just scratched the surface; you've seen the assignment operator in the section on object life cycles, the basic arithmetic operators, the shorthand arithmetic operators, and the comparison operators. Overloading the stream insertion and extraction operators is also useful. In addition, there are some tricky, but interesting, things you can do with operator overloading that you might not anticipate at first. The Standard Library uses operator overloading extensively. Chapter 15 explains how and when to overload the rest of the operators. Chapters 16 to 20 cover the Standard Library.

## BUILDING STABLE INTERFACES

Now that you understand all the gory syntax of writing classes in C++, it helps to revisit the design principles from Chapters 5 and 6. Classes are the main unit of abstraction in C++. You should apply the principles of abstraction to your classes to separate the interface from the implementation as much as possible. Specifically, you should make all data members private and provide getter and setter methods for them. This is how the SpreadsheetCell class is implemented. mValue is private; set() sets this value, while getValue() and getString() retrieve the value.

### Using Interface and Implementation Classes

Even with the preceding measures and the best design principles, the C++ language is fundamentally unfriendly to the principle of abstraction. The syntax requires you to combine your public interfaces and private (or protected) data members and methods together in one class definition, thereby exposing some of the internal implementation details of the class to its clients. The downside of this is that if you have to add new non-public methods or data members to your class, all the clients of the class have to be recompiled. This can become a burden in bigger projects.

The good news is that you can make your interfaces a lot cleaner and hide all implementation details, resulting in stable interfaces. The bad news is that it takes a bit of coding. The basic principle is to define two classes for every class you want to write: the interface class and the implementation class. The implementation class is identical to the class you would have written if you were not taking this approach. The interface class presents public methods identical to those of the implementation class, but it only has one data member: a pointer to an implementation class object. This is called the pimpl idiom, private implementation idiom, or bridge pattern. The interface class method implementations simply call the equivalent methods on the implementation class object. The result of this is that no matter how the implementation changes, it has no impact on the public interface class. This reduces the need for recompilation. None of the clients that use the interface class need to be recompiled if the implementation (and only the implementation) changes. Note that this idiom only works if the single data member is a pointer to the implementation class. If it were a by-value data member, the clients would have to be recompiled when the definition of the implementation class changes.

To use this approach with the Spreadsheet class, define a public interface class, Spreadsheet, that looks like this:

```
#include "SpreadsheetCell.h"
#include <memory>

// Forward declarations
class SpreadsheetApplication;
```

```
class Spreadsheet
{
    public:
        Spreadsheet( const SpreadsheetApplication& theApp,
                     size_t width = kMaxWidth, size_t height = kMaxHeight );
        Spreadsheet( const Spreadsheet& src );
        ~Spreadsheet();

        Spreadsheet& operator=( const Spreadsheet& rhs );

        void setCellAt( size_t x, size_t y, const SpreadsheetCell& cell );
        SpreadsheetCell& getCellAt( size_t x, size_t y );

        size_t getId() const;

        static const size_t kMaxHeight = 100;
        static const size_t kMaxWidth = 100;

        friend void swap( Spreadsheet& first, Spreadsheet& second ) noexcept;

    private:
        class Impl;
        std::unique_ptr<Impl> mImpl;
};
```

The implementation class, Impl, is a private nested class, because no one else besides the Spreadsheet class needs to know about the implementation class. The Spreadsheet class now contains only one data member: a pointer to an Impl instance. The public methods are identical to the old Spreadsheet.

The nested Spreadsheet::Impl class has almost the same interface as the original Spreadsheet class. However, because the Impl class is a private nested class of Spreadsheet, you cannot have the following global friend swap() function that swaps two Spreadsheet::Impl objects:

```
friend void swap( Spreadsheet::Impl& first, Spreadsheet::Impl& second ) noexcept;
```

Instead, a private swap() method is defined for the Spreadsheet::Impl class as follows:

```
void swap( Impl& other ) noexcept;
```

The implementation is straightforward, but you need to remember that this is a nested class, so you need to specify Spreadsheet::Impl::swap() instead of just Impl::swap(). The same holds true for the other members. For details, see the section on nested classes earlier in this chapter. Here is the swap() method:

```
void Spreadsheet::Impl::swap( Impl& other ) noexcept
{
    using std::swap;

    swap( mWidth, other.mWidth );
    swap( mHeight, other.mHeight );
    swap( mCells, other.mCells );
}
```

Now that the Spreadsheet class has a unique_ptr to the implementation class, the Spreadsheet class needs to have a user-declared destructor. Since we don't need to do anything in this destructor, it can be defaulted in the implementation file as follows:

```
Spreadsheet::~Spreadsheet() = default;
```

This shows that you can default a special member function not only in the class definition, but also in the implementation file.

The implementations of the Spreadsheet methods, such as setCellAt() and getCellAt(), just pass the request on to the underlying Impl object:

```
void Spreadsheet::setCellAt(size_t x, size_t y, const SpreadsheetCell& cell)
{
    mImpl->setCellAt(x, y, cell);
}
```

```
SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y)
{
    return mImpl->getCellAt(x, y);
}
```

The constructors for the Spreadsheet must construct a new Impl to do its work:

```
Spreadsheet::Spreadsheet(SpreadsheetApplication& theApp,
                           size_t width, size_t height)
{
    mImpl = std::make_unique<Impl>(theApp, width, height);
}
```

```
Spreadsheet::Spreadsheet(const Spreadsheet& src)
{
    mImpl = std::make_unique<Impl>(*src.mImpl);
}
```

The copy constructor looks a bit strange because it needs to copy the underlying Impl from the source spreadsheet. The copy constructor takes a reference to an Impl, not a pointer, so you must dereference the mImpl pointer to get to the object itself so the constructor call can take its reference.

The Spreadsheet assignment operator must similarly pass on the assignment to the underlying Impl:

```
Spreadsheet& Spreadsheet::operator=(const Spreadsheet& rhs)
{
    *mImpl = *rhs.mImpl;
    return *this;
}
```

The first line in the assignment operator looks a little odd. The Spreadsheet assignment operator needs to forward the call to the Impl assignment operator, which only runs when you copy direct objects. By dereferencing the mImpl pointers, you force direct object assignment, which causes the assignment operator of Impl to be called.

The swap() function simply swaps the single data member:

```
void swap(Spreadsheet& first, Spreadsheet& second) noexcept
{

