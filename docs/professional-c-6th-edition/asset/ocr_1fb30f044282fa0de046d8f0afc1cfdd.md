a member function const that actually modifies a data member, the compiler will complain. const member functions work by making it appear inside the member function that you have a reference-to- const to each data member. Thus, if you try to change a data member, the compiler will flag an error.

You cannot declare a static member function const, because it is redundant. Static member func‐ tions do not work on a specific instance of the class, so it would be impossible for them to change internal values.

You can call const and non-const member functions on a non-const object. However, you can only call const member functions on a const object. Here are some examples:

```
```cpp
SpreadsheetCell myCell ( 5 );
printf("%s", myCell.getValue()); // OK
myCell.setString("10"); // OK

const SpreadsheetCell myCellConstRef ( myCell );
printf("%s", myCellConstRef.getValue()); // OK
myCellConstRef.setString("10"); // Compilation Error!
```
```

You should get into the habit of declaring const all member functions that don’t modify the object so that you can use references to const objects in your program.

Note that const objects can still be destroyed, and their destructor can be called. Nevertheless, destructors are not allowed to be declared const.

# mutable Data Members

Sometimes you write a member function that is “logically” const but happens to change a data member of the object. This modification has no effect on any user-visible data, but is technically a change, so the compiler won’t let you declare the member function const. For example, suppose that you want to profile your spreadsheet application to obtain information about how often data is being read. A crude way to do this would be to add a counter to the SpreadsheetCell class that counts each call to getValue() or getString(). Unfortunately, that makes those member functions non-const in the compiler’s eyes, which is not what you intended. The solution is to make your new counter variable mutable, which tells the compiler that it’s OK to change it in a const member func‐ tion. Here is the new SpreadsheetCell class definition:

```
```cpp
export class SpreadsheetCell
{
    // Omitted for brevity
    private:
        double m_value { 0 };
        mutable unsigned m_numAccesses { 0 };
};
```
```

Here are the definitions for getValue() and getString():

```
```cpp
double SpreadsheetCell::getValue() const
{
    ++m_numAccesses;
    return m_value;
}
```
```