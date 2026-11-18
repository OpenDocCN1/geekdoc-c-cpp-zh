17 If, in the declaration of a function template with a non-type template-parameter, the non-type template-parameter is used in an expression in the function parameter-list and, if the corresponding template-argument is deduced, the template-argument type shall match the type of the template-parameter exactly, except that a template-argument deduced from an array bound may be of any integral type.144) [Example:

```
template<int i> class A { /* ... */ };
template<short> void f(A<&i>);
void k1()
{
    int n;
    A<1> a;       // error: deduction fails for conversion from int to short
    f<(a)>;       // OK
}
```

```
template<const short c> class B { };
template<short> void g(B<&c>);
void k2()
{
    B<1> b;
    g(b);         // OK: cv-qualifiers are ignored on template parameter types
}
```

[end example]

18 A template-argument can be deduced from a function, pointer to function, or pointer to member function type.

[Example:

```
template<class T> void f(void(*)(T,int));
template<class T> void foo(T,int);
void g(int,int);
void g(char,int);
void h(int,int,int);
void h(char,int,int);
int m()
{
    f(g);         // error: ambiguous
    f(h);         // OK: void h(char,int) is a unique match
    f(foo);       // error: type deduction fails because foo is a template
}
```

[end example]

19 A template-parameter cannot be deduced from the type of a function default argument. [Example:

```
template<class T> void f(T = 5, T = 7);
void g()
{
    f(1);         // OK: call f<int>(1,7)
    f();          // error: cannot deduce T
    f<int>();     // OK: call f<int>(5,7)
}
```

[end example]

20 The template-argument corresponding to a template template-parameter is deduced from the type of the template-argument of a class template specialization used in the argument list of a function call. [Example:

144) Although the template-argument corresponding to a template-parameter of type bool may be deduced from an array bound, the resulting value will always be true because the array bound will be non-zero.

§ 14.8.2.5