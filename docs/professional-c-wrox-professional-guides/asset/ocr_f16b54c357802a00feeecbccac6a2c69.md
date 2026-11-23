differ. For example, in the `SpreadsheetCell` class you could rename both `setString()` and `setValue()` to `set()`. The class definition now looks like this:

![](bbox=[0.1, 0.155, 0.15, 0.22])

```
class SpreadsheetCell
{
    public:
        // Omitted for brevity
        // void set(double inValue);
        void set(const string& inString);
    }; // Omitted for brevity
```

Code snippet from SpreadsheetCellMethods\SpreadsheetCell.b

The implementations of the set() methods stay the same. Note that the double constructor that previously called setValue() must now call set(). When you write code to call set(), the compiler determines which instance to call based on the parameter you pass: If you pass a string the compiler calls the string instance; if you pass a double the compiler calls the double instance. This is called overload resolution.

You might be tempted to do the same thing for getValue() and getString(): Rename each of them to get(). However, that does not compile. C++ does not allow you to overload a method name based only on the return type of the method because in many cases it would be impossible for the compiler to determine which instance of the method to call. For example, if the return value of the method is not captured anywhere, the compiler has no way to tell which instance of the method you wanted.

Note also that you can overload a method based on const. That is, you can write two methods with the same name and same parameters, one of which is declared const and one of which is not. The compiler will call the const method if you have a const object and the non-const method if you have a non-const object.

![](bbox=[0.05, 0.61, 0.1, 0.63])

Overloaded methods can be explicitly deleted, which can be used to disallow calling a member function with particular parameters. For example, suppose you have the following class:

```
class MyClass
{
    public:
        void foo(int i);
};
```

The foo() method can be called as follows:

```
MyClass c;
c.foo(123);
c.foo(1.23);
```

For the second line, the compiler will convert the double value (1.23) to an integer value (1) and then call foo(int i). The compiler might give you a warning, but it will perform this implicit