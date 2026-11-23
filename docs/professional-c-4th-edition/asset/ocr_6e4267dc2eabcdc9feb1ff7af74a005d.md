# Accessing static Data Members Outside Methods

Access control specifiers apply to static data members: sCounter is private, so it cannot be accessed from outside class methods. If sCounter was public, you could access it from outside class methods by specifying that the variable is part of the Spreadsheet class with the :: scope resolution operator:

```
int c = Spreadsheet::sCounter;
```

However, it’s not recommended to have public data members (const static members discussed in the next section are an exception). You should grant access through public get/set methods. If you want to grant access to a static data member, you need to implement static get/set methods.

# const static Data Members

Data members in your class can be declared const, meaning they can’t be changed after they are created and initialized. You should use static const (or const static) data members in place of global constants when the constants apply only to the class, also called class constants. static const data members of integral and enumeration types can be defined and initialized inside the class definition without making them inline variables. For example, you might want to specify a maximum height and width for spreadsheets. If the user tries to construct a spreadsheet with a greater height or width than the maximum, the maximum is used instead. You can make the maximum height and width static const members of the Spreadsheet class:

```
class Spreadsheet
{
    public:
    // Omitted for brevity
    static const size_t kMaxHeight = 100;
    static const size_t kMaxWidth = 100;
};
```

You can use these new constants in your constructor as follows:

```
Spreadsheet::Spreadsheet(size_t width, size_t height)
    : mId(sCounter++)
    , mWidth(std::min(width, kMaxWidth)) // std::min() requires <algorithm>
    , mHeight(std::min(height, kMaxHeight))
{
    mCells = new SpreadsheetCell*[mWidth];
    for (size_t i = 0; i < mWidth; i++) {
        mCells[i] = new SpreadsheetCell[mHeight];
    }
}
```

> NOTE Instead of automatically clamping the width and height to their maximum, you could also decide to throw an exception when the width or height exceed their maximum. However, the destructor will not be called when you throw an exception from a constructor, so you need to be careful with this. This is further explained in Chapter 14.