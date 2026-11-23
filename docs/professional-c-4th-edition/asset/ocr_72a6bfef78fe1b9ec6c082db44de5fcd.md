Note that you don't need a SpreadsheetCell.cpp source file, because there is nothing to implement. Most methods are pure virtual, and the destructor is explicitly defaulted in the class definition.

# The Individual Derived Classes

Writing the StringSpreadsheetCell and doubleSpreadsheetCell classes is just a matter of implementing the functionality that is defined in the parent. Because you want clients to be able to instantiate and work with string cells and double cells, the cells can't be abstract—they must implement all of the pure virtual methods inherited from their parent. If a derived class does not implement all pure virtual methods from the base class, then the derived class is abstract as well, and clients will not be able to instantiate objects of the derived class.

# StringSpreadsheetCell Class Definition

The first step in writing the class definition of StringSpreadsheetCell is to inherit from SpreadsheetCell.

Next, the inherited pure virtual methods are overridden, this time without being set to zero.

Finally, the string cell adds a private data member, mValue, which stores the actual cell data. This data member is an std::optional, which is defined since C++17 in the <optional> header file. The optional type is a class template, so you have to specify the actual type that you need between angled brackets, as in optional<string>. Class templates are discussed in detail in Chapter 12. By using an optional, it is possible to distinguish whether a value for a cell has been set or not. The optional type is discussed in detail in Chapter 20, but its basic use is rather easy, as the next section shows.

```
class StringSpreadsheetCell : public SpreadsheetCell
{
public:
    virtual void set(std::string_view inString) override;
    virtual std::string getString() const override;

private:
    std::optional<std::string> mValue;
};
```

# StringSpreadsheetCell Implementation

The source file for StringSpreadsheetCell contains the implementation of the methods. The set() method is straightforward because the internal representation is already a string. The getString() method has to keep into account that mValue is of type optional, and that it might not have a value. When mValue doesn't have a value, getString() should return the empty string. This is made easy with the value_or() method of std::optional. By using mValue.value_or(""), the real value is returned if mValue contains an actual value, otherwise the empty string is returned.

```
void StringSpreadsheetCell::set(string_view inString)
{
    mValue = inString;
}
```