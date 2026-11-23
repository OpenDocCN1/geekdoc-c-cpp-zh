# ### C++11 Explicitly Defaulted and Deleted Assignment Operator

You can explicitly default or delete a compiler generated assignment operator as follows:

```
SpreadsheetCell& operator=(const SpreadsheetCell& rhs) = default;
```

or

```
SpreadsheetCell& operator=(const SpreadsheetCell& rhs) = delete;
```

# ## Distinguishing Copying from Assignment

It is sometimes difficult to tell when objects are initialized with a copy constructor rather than assigned to with the assignment operator. Essentially, things that look like a declaration are going to be using copy constructors and things that look like assignment statements will be handled by the assignment operator. Consider the following code:

```
SpreadsheetCell myCell(5);
SpreadsheetCell anotherCell(myCell);
```

AnotherCell is constructed with the copy constructor.

```
SpreadsheetCell aThirdCell = myCell;
```

aThirdCell is also constructed with the copy constructor, because this is a declaration. This line does not call operator=! This syntax is just another way to write: SpreadsheetCell aThirdCell(myCell);. However:

```
anotherCell = myCell; // Calls operator= for anotherCell.
```

Here anotherCell has already been constructed, so the compiler calls operator=.

# ## Objects as Return Values

When you return objects from functions or methods, it is sometimes difficult to see exactly what copying and assignment is happening. Recall that the code for getString() looks like this:

```
string SpreadsheetCell::getString() const
{
    return mString;
}
```

Now consider the following code:

```
SpreadsheetCell myCell2(5);
string s1;
s1 = myCell2.getString();
```