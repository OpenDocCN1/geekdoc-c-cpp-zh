You can use these operators to compare SpreadsheetCells to other SpreadsheetCells, and to doubles and ints:

```
if (myCell > aThirdCell || myCell < 10) (
    cout << myCell.getValue() << endl;
)
```

Code snippet from OperatorOverloading/SpreadsheetCellTest.cpp

# Building Types with Operator Overloading

Many people find the syntax of operator overloading tricky and confusing, at least at first. The irony is that it's supposed to make things simpler. As you've discovered, that doesn't mean simpler for the person writing the class, but simpler for the person using the class. The point is to make your new classes as similar as possible to built-in types such as int and double: It's easier to add objects using + than to remember whether the method name you should call is add() or sum().

> Provide operator overloading as a service to clients of your class.

At this point, you might be wondering exactly which operators you can overload. The answer is "almost all of them — even some you've never heard of." You have actually just scratched the surface: You've seen the assignment operator in the section on object life cycles, the basic arithmetic operators, the shorthand arithmetic operators, and the comparison operators. Overloading the stream insertion and extraction operators is also useful. In addition, there are some tricky, but interesting, things you can do with operator overloading that you might not anticipate at first. The STL uses operator overloading extensively. Chapter 18 explains how and when to overload the rest of the operators. Chapters 11 to 17 cover the STL.

# BUILDING STABLE INTERFACES

Now that you understand all the gory syntax of writing classes in C++, it helps to revisit the design principles from Chapters 3 and 4. Classes are the main unit of abstraction in C++. You should apply the principles of abstraction to your classes to separate the interface from the implementation as much as possible. Specifically, you should make all data members protected or private and provide getter and setter methods for them. This is how the SpreadsheetCell class is implemented. mValue and mString are protected; set(), getValue(), and getString() set and retrieve those values. That way you can keep mValue and mString in sync internally without worrying about clients delving in and changing those values.

# Using Interface and Implementation Classes

Even with the preceding measures and the best design principles, the C++ language is fundamentally unfriendly to the principle of abstraction. The syntax requires you to combine your public