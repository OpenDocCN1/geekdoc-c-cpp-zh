```
void f(int, int);           // a parameter with a default argument
void f(int, int = 7);
void h();
void f(3);                  // OK, calls f(3, 7)
void f(int = 1, int);       // error: does not use default from surrounding scope
}
void m() {
    void f(int, int);       // has no defaults
    f(4);                   // error: wrong number of arguments
    void f(int, int = 5);   // OK
    f(4);                   // OK, calls f(4, 5);
    void f(int, int = 5);   // error: cannot redefine, even to same value
}
void n() {
    f(6);                   // OK, calls f(6, 7)
}
```

— end example] For a given inline function defined in different translation units, the accumulated sets of default arguments at the end of the translation units shall be the same; see 3.2. If a friend declaration specifies a default argument expression, that declaration shall be a definition and shall be the only declaration of the function or function template in the translation unit.

5 The default argument has the same semantic constraints as the initializer in a declaration of a variable of the parameter type, using the copy-initialization semantics (8.6). The names in the default argument are bound, and the semantic constraints are checked, at the point where the default argument appears. Name lookup and checking of semantic constraints for default arguments in function templates and in member functions of class templates are performed as described in 14.7.1. [Example: In the following code, g will be called with the value f(2):

```
int a = 1;
int f(int);
int g(int x = f(a));        // default argument: f(::a)

void h() {
    a = 2;
    {
    int a = 3;
    int g();                // g(f(::a))
    }
}
```

— end example] [Note: In member function declarations, names in default arguments are looked up as described in 3.4.1. Access checking applies to names in default arguments as described in Clause 11. — end note]

6 Except for member functions of class templates, the default arguments in a member function definition that appears outside of the class definition are added to the set of default arguments provided by the member function declaration in the class definition; the program is ill-formed if a default constructor (12.1), copy or move constructor, or copy or move assignment operator (12.8) is so declared. Default arguments for a member function of a class template shall be specified on the initial declaration of the member function within the class template. [Example:

```
class C {
    void f(int i = 3);
    void g(int i, int j = 99);
};
```