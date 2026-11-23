In C++, a struct and a union can have methods just like a class. In fact, the only difference is that the default access specifier for a struct and union is public while the default for a class is private. For example, the SpreadsheetCell class can be rewritten using a struct as follows:

```
struct SpreadsheetCell
{
    void setValue(double inValue);
    double getValue() const;
    protected:
    double mValue;
};
```

The following table summarizes the meanings of the three access specifiers:

| ACCESS SPECIFICATION | MEANING | WHEN TO USE |
|---|---|---|
| public | Any code can call a public method or access a public member of an object. | Behaviors (methods) that you want clients to use. Access methods for private and protected data members. |
| protected | Any method of the class can call a protected method and access a protected member. Methods of a subclass (see Chapter 8) can call a protected method or access a protected member of a superclass. | "Helper" methods that you do not want clients to use. Most, or better still, all, data members. |
| private | Only methods of the class can call a private method and access a private member. Methods in subclasses cannot access private methods or members in a superclass. | Only if you want to restrict access from subclasses. |

# Order of Declarations

You can declare your methods, members, and access control specifiers in any order: C++ does not impose any restrictions, such as methods before members or public before private. Additionally, you can repeat access specifiers. For example, the SpreadsheetCell definition could look like the following:

![](bbox=[0.05, 0.76, 0.1, 0.83])

```
class SpreadsheetCell
{
public:
    void setValue(double inValue);
protected:
    double mValue;
public:
    double getValue() const;
};
```