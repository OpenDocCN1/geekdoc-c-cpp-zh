one for you that initializes each data member in the new object from its equivalent data member in the source object. For object data members, this initialization means that their copy constructors are called.

Here is the declaration for a copy constructor in the SpreadsheetCell class:

```
```cpp
class SpreadsheetCell
{
    public:
        SpreadsheetCell(const SpreadsheetCell& src);    // Remainder of the class definition omitted for brevity
};
```
```

Code snippet from SpreadsheetCellCopyCtor/SpreadsheetCell.h

The copy constructor takes a const reference to the source object. Like other constructors, it does not return a value. Inside the constructor, you should copy all the data fields from the source object. Technically, of course, you can do whatever you want in the copy constructor, but it's generally a good idea to follow expected behavior and initialize the new object to be a copy of the old one. Here is a sample implementation of the SpreadsheetCell copy constructor:

```
```cpp
SpreadsheetCell::SpreadsheetCell(const SpreadsheetCell& src) :
    mValue(src.mValue), mString(src.mString)
{
}
```
```

Code snippet from SpreadsheetCellCopyCtor/SpreadsheetCell.cpp

Note the use of the ctor-initializer. The difference between setting values in the ctor-initializer and in the copy constructor body is examined later in the section on assignment.

> > Given a set of member variables, called m1, m2, ... mn, the compiler-generated copy constructor can be expressed as:
> > 
> > ```cpp
> > classname::classname(const classname& src) :
> >     m1(src.m1), m2(src.m2), ... mn(src.mn) { }
> > ```
> > 
> > Therefore, in most circumstances, there is no need for you to specify a copy constructor yourself. However, under certain conditions, this default copy constructor is not sufficient. These conditions are covered in Chapter 7.

# When the Copy Constructor Is Called

The default semantics for passing arguments to functions in C++ is pass-by-value. That means that the function or method receives a copy of the value or object. Thus, whenever you pass an object to a function or method the compiler calls the copy constructor of the new object to initialize it. For