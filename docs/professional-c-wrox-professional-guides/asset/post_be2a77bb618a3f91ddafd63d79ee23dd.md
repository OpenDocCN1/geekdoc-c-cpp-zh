
Again, you should write both const and non-const versions of the operator. The implementation of the const version is identical to the non-const, so it is not shown here.

You may find it confusing that operator* and operator-> are asymmetric, but, once you see them a few times, you'll get used to it.

## What in the World is operator ->* ?

It's perfectly legitimate in C++ to take the addresses of class members and methods in order to obtain pointers to them. However, you can't access a non-static member or call a non-static method without an object. The whole point of class members and methods is that they exist on a per-object basis. Thus, when you want to call the method or access the member via the pointer, you must dereference the pointer in the context of an object. The following example demonstrates this. Chapter 21 discusses the syntactic details in the section called "Pointers to Methods and Members." You can ignore these details for this example; the only important parts for now are the .* and the ->* operators:

```
SpreadsheetCell myCell;
double (SpreadsheetCell::*methodPtr)() const = &SpreadsheetCell::getValue;
cout << (myCell.*methodPtr)() << endl;
```

Note the use of the .* operator to dereference the method pointer and call the method. There is also an equivalent operator->* for calling methods via pointers when you have a pointer to an object instead of the object itself. The operator looks like this:

```
SpreadsheetCell* myCell = new SpreadsheetCell();
double (SpreadsheetCell::*methodPtr)() const = &SpreadsheetCell::getValue;
cout << (myCell->*methodPtr)() << endl;
```

C++ does not allow you to overload operator.* (just as you can't overload operator.,), but you could overload operator->*. However, it is very tricky, and, given that most C++ programmers don't even know that you can access methods and members through pointers, it's probably not worth the trouble. The C++11 shared_ptr template in the standard library, for example, does not overload operator->*.

## WRITING CONVERSION OPERATORS

Going back to the SpreadsheetCell example, consider these two lines of code:

```
SpreadsheetCell cell(1.23);
string str = cell; // DOES NOT COMPILE!
```

A SpreadsheetCell contains a string representation, so it seems logical that you could assign it to a string variable. Well, you can't. The compiler tells you that it doesn't know how to convert a SpreadsheetCell to a string. You might be tempted to try forcing the compiler to do what you want like this:

```
string str = (string)cell; // STILL DOES NOT COMPILE!
```

First, the preceding code still doesn't compile because the compiler still doesn't know how to convert the SpreadsheetCell to a string. It already knew from the first line what you wanted to do, and it would do it if it could. Second, it's a bad idea in general to add gratuitous casts to your program. Even if the compiler allowed this cast to compile, it probably wouldn't do the right thing at run time. For example, it might try to interpret the bits representing your object as a string.

If you want to allow this kind of assignment, you must tell the compiler how to perform it. Specifically, you can write a conversion operator to convert SpreadsheetCells to strings. The prototype looks like this:

```
class SpreadsheetCell
{
public:
    // Omitted for brevity
    operator string() const;
    // Omitted for brevity
};
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCell.h

The name of the function is operator string. It has no return type because the return type is specified by the name of the operator: string. It is const because it doesn't change the object on which it is called. The implementation looks as follows.

```
SpreadsheetCell::operator string() const
{
    return mString;
}
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCell.cpp

That's all you need to do to write a conversion operator from SpreadsheetCell to string. Now the compiler accepts the following lines and does the right thing at run time:

```
SpreadsheetCell cell(1.23);
string str = cell; // Works as expected
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCellTest.cpp

You can write conversion operators for any type with this same syntax. For example, here is the prototype for a double conversion operator from SpreadsheetCell:

```
class SpreadsheetCell
{
 public:
 // Omitted for brevity
 operator string() const;
 operator double() const;
 };
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCell.h

The implementation looks as follows:

```
SpreadsheetCell::operator double() const
{
 return mValue;
 }
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCell.cpp

Now you can write code like the following:

```
SpreadsheetCell cell(1.23);
double d1 = cell;
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCellTest.cpp

## Ambiguity Problems with Conversion Operators

Note that writing the double conversion operator for the SpreadsheetCell object introduces an ambiguity problem. Consider this line:

```
SpreadsheetCell cell(1.23);
double d2 = cell + 3.3; // DOES NOT COMPILE IF YOU DEFINE operator double()
```

This line now fails to compile. It worked before you wrote operator double(), so what's the problem now? The issue is that the compiler doesn't know if it should convert cell to a double with operator double() and perform double addition, or convert 3.3 to a SpreadsheetCell with the double constructor and perform SpreadsheetCell addition. Before you wrote operator double(), the compiler had only one choice: Convert 3.3 to a SpreadsheetCell with the double constructor and perform SpreadsheetCell addition. However, now the compiler could do either. It doesn't want to make a choice for you, which you might not like, so it refuses to make any choice at all.

The usual pre-C++11 solution to this conundrum is to make the constructor in question explicit, so that the automatic conversion using that constructor is prevented. However, we don't want that constructor to be explicit because we generally like the automatic conversion of doubles to SpreadsheetCells, as explained in Chapter 7. You might try to solve the problem by making the double conversion operator explicit, but this is not allowed in pre-C++11. With C++11, this is allowed, as follows:

```
explicit operator double() const;
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCell.h

The following code demonstrates its use:

```
SpreadsheetCell cell = 6.6;    // [1]
string str = cell;            // [2]
double d1 = static_cast<double>(cell); // [3]
double d2 = static_cast<double>(cell + 3.3); // [4]
```

Code snippet from Conversions\SpreadsheetCell\SpreadsheetCellTest.cpp

The different lines in the preceding code are explained in the following list:

- [1] Uses the implicit conversion from a double to a SpreadsheetCell. Because this is in the declaration, this is done by calling the constructor that accepts a double.
- [2] Uses the operator string() conversion operator.
- [3] Uses the operator double() conversion operator. Note that because this conversion operator is now declared explicit, the cast is required.
- [4] Uses the implicit conversion of 3.3 to a SpreadsheetCell, followed by operator+ on two SpreadsheetCells, followed by a required explicit cast to invoke operator double().

## Conversions for Boolean Expressions

Sometimes it is useful to be able to use objects in Boolean expressions. For example, programmers often use pointers in conditional statements like this:

```
if (ptr != nullptr) ( /* Perform some dereferencing action. */ )
```

Sometimes they write shorthand conditions such as:

```
if (ptr) ( /* Perform some dereferencing action. */ )
```

Other times, you see code as follows:

```
if (ptr) ( /* Do something. */ )
```

Currently, none of the preceding expressions comply with the Pointer smart pointer class defined earlier. However, you can add a conversion operator to the class to convert it to a pointer type. Then, the comparisons to nullptr, as well as the object alone in an if statement, will trigger the conversion to the pointer type. The usual pointer type for the conversion operator is void*. Here is the modified Pointer class:
