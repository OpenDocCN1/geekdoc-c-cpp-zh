4 A template template-parameter P is at least as specialized as a template template-argument A if, given the following rewrite to two function templates, the function template corresponding to P is at least as specialized as the function template corresponding to A according to the partial ordering rules for function templates (17.5.6.2). Given an invented class template X with the template parameter list of A (including default arguments):

+   (4.1) — Each of the two function templates has the same template parameters, respectively, as P or A.

+   (4.2) — Each function template has a single function parameter whose type is a specialization of X with template arguments corresponding to the template parameters from the respective function template where, for each template parameter PP in the template parameter list of the function template, a corresponding template argument AA is formed. If PP declares a parameter pack, then AA is the pack expansion PP ... (17.5.3); otherwise, AA is the id-expression PP.

If the rewrite produces an invalid type, then P is not at least as specialized as A.

# 17.4 Type equivalence [temp.type]

1 Two template-ids refer to the same class, function, or variable if

+   (1.1) — their template-names, operator-function-ids, or literal-operator-ids refer to the same template and
+   (1.2) — their corresponding type template-arguments are the same type or
+   (1.3) — their corresponding non-type template-arguments of integral or enumeration type have identical values and
+   (1.4) — their corresponding non-type template-arguments of pointer type refer to the same object or function or are both the null pointer value and
+   (1.5) — their corresponding non-type template-arguments of pointer-to-member type refer to the same class member or are both the null member pointer value and
+   (1.6) — their corresponding non-type template-arguments of reference type refer to the same object or function and
+   (1.7) — their corresponding template template-arguments refer to the same template.

> [Example:
> template<class E, int size> class buffer { /* ... */ };
> buffer<char, 2*512> x;
> buffer<char, 1024> y;
> declares x and y to be of the same type, and
> 
> template<class T, void(*err_fct)()> class list { /* ... */ };
> list<int, error_handler<1>> x1;
> list<int, error_handler<2>> x2;
> list<int, error_handler<2>> x3;
> list<char, error_handler<4>> x4;
> declares x2 and x3 to be of the same type. Their differs from the types of x1 and x4.
> 
> template<class T> struct X {};
> template<class T> struct Y {};
> X<Y<int> > z;
> declares y and z to be of the same type. — end example]

2 If an expression e is type-dependent (17.6.2.2), decltype(e) denotes a unique dependent type. Two such decltype-specifiers refer to the same type only if their expressions are equivalent (17.5.6.1). [Note: However,