Example 2.5, you can see that fraction.h contains class definition code of Fraction and is itself a client of QString.

# EXAMPLE 2.5 src/classes/fraction/fraction.h

```
#ifndef _FRACTION_H_
#define _FRACTION_H_

#include <QString>

class Fraction {
public:
    void set(int numerator, int denominator);
    double toDouble() const;
    QString toString() const;

private:
    int m_Numerator;
    int m_Denominator;
};

#endif
```

The access specifiers, public, protected, and private, are used in a class definition to specify where in a program the affected members can be accessed. The following list provides an informal first approximation of the definitions of these three terms. Refinements are contained in footnotes.

+   - A public member can be accessed (using an object of the class)² anywhere in a program that #includes the class definition file.
+   - A protected member can be accessed inside the definition of a member function of its own class, or a member function of a derived class.³
+   - A private member is only accessible by member functions of its own class.⁴

Class members are private by default. If there is no access specifier preceding a member declaration in a class definition, the member is private.

²public static members can be accessed without an object. We discuss this in Section 2.9.
³Chapter 6, “Inheritance and Polymorphism,” discusses derived classes.
⁴Private members are also accessible by friends of the class, which we discuss in Section 2.6.