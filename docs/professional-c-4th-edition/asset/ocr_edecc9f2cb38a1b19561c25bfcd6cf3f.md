non-const reference to a constant. That would mean you could change the value of the constant, 5, which doesn't make sense. unnamedRef2 works because it's a const reference, so you cannot for example write "unnamedRef2 = 7".

```
int &unnamedRef1 = 5; // DOES NOT COMPILE
const int &unnamedRef2 = 5; // Works as expected
```

The same holds for temporary objects. You cannot have a non-const reference to a temporary object, but a const reference is fine. For example, suppose you have the following function returning an std::string object:

```
std::string getString() { return "Hello world!"; }
```

You can have a const reference to the result of calling getString(), and that const reference keeps the std::string object alive until the reference goes out of scope:

```
std::string& string1 = getString(); // DOES NOT COMPILE
const std::string& string2 = getString(); // Works as expected
```

# Modifying References

A reference always refers to the same variable to which it is initialized; references cannot be changed once they are created. This rule leads to some confusing syntax. If you "assign" a variable to a reference when the reference is declared, the reference refers to that variable. However, if you assign a variable to a reference after that, the variable to which the reference refers is changed to the value of the variable being assigned. The reference is not updated to refer to that variable. Here is a code example:

```
int x = 3, y = 4;
int& xRef = x;
xRef = y; // Changes value of x to 4. Doesn't make xRef refer to y.
```

You might try to circumvent this restriction by taking the address of y when you assign it:

```
xRef = &y; // DOES NOT COMPILE!
```

This code does not compile. The address of y is a pointer, but xRef is declared as a reference to an int, not a reference to a pointer.

Some programmers go even further in their attempts to circumvent the intended semantics of references. What if you assign a reference to a reference? Won't that make the first reference refer to the variable to which the second reference refers? You might be tempted to try this code:

```
int x = 3, z = 5;
int& xRef = x;
int& zRef = z;
zRef = xRef; // Assigns values, not references
```

The final line does not change zRef. Instead, it sets the value of z to 3, because xRef refers to x, which is 3.

> WARNING You cannot change the variable to which a reference refers after it is initialized; you can change only the value of that variable.