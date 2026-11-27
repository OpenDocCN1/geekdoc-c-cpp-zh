# # 13 Overloading [over]

When two or more different declarations are specified for a single name in the same scope, that name is said to be overloaded. By extension, two declarations in the same scope that declare the same name but with different types are called overloaded declarations. Only function and function template declarations can be overloaded; variable and type declarations cannot be overloaded.

When an overloaded function name is used in a call, which overloaded function declaration is being referenced is determined by comparing the types of the arguments at the point of use with the types of the parameters in the overloaded declarations that are visible at the point of use. This function selection process is called overload resolution and is defined in 13.3. [Example:

```
double abs(double);
int abs(int);

abs(1);        // calls abs(int);
abs(1.0);      // calls abs(double);
— end example ]
```

# ## 13.1 Overloadable declarations [over.load]

Not all function declarations can be overloaded. Those that cannot be overloaded are specified here. A program is ill-formed if it contains two such non-overloadable declarations in the same scope. [Note: This restriction applies to explicit declarations in a scope, and between such declarations and declarations made through a using-declaration (7.3.3). It does not apply to sets of functions fabricated as a result of name lookup (e.g., because of using-directives) or overload resolution (e.g., for operator functions). — end note]

+   Certain function declarations cannot be overloaded:
+   (2.1) — Function declarations that differ only in the return type, the exception specification (15.4), or both cannot be overloaded.
+   (2.2) — Member function declarations with the same name and the same parameter-type-list (8.3.5) cannot be overloaded if any of them is a static member function declaration (9.2.3). Likewise, member function template declarations with the same name, the same parameter-type-list, and the same template parameter lists cannot be overloaded if any of them is a static member function template declaration. The types of the implicit object parameters constructed for the member functions for the purpose of overload resolution (13.3.1) are not considered when comparing parameter-type-lists for enforcement of this rule. In contrast, if there is no static member function declaration among a set of member function declarations with the same name and the same parameter-type-list, then these member function declarations can be overloaded if they differ in the type of their implicit object parameter. [Example:

```
class X {
    static void f();
    void f();            // ill-formed
    void f() const;      // ill-formed
    void f() const volatile; // ill-formed
    void g();
    void g() const;      // OK: no static g
    void g() const volatile; // OK: no static g
};
```