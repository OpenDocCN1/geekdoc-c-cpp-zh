described in 17.8.2.5.

2 If, for the set of function templates so considered, there is either no match or more than one match after partial ordering has been considered (17.5.6.2), deduction fails and, in the declaration cases, the program is ill-formed.

# 17.8.3 Overload resolution [temp.over]

1 A function template can be overloaded either by (non-template) functions of its name or by (other) function templates of the same name. When a call to that name is written (explicitly, or implicitly using the operator notation), template argument deduction (17.8.2) and checking of any explicit template arguments (17.3) are performed for each function template to find the template argument values (if any) that can be used with that function template to instantiate a function template specialization that can be invoked with the call arguments. For each function template, if the argument deduction and checking succeeds, the template-arguments (deduced and/or explicit) are used to synthesize the declaration of a single function template specialization which is added to the candidate functions set to be used in overload resolution. If, for a given function template, argument deduction fails or the synthesized function template specialization would be ill-formed, no such function is added to the set of candidate functions for that template. The complete set of candidate functions includes all the synthesized declarations and all of the non-template overloaded functions of the same name. The synthesized declarations are treated like any other functions in the remainder of overload resolution, except as explicitly noted in 16.3.3.143

```
template<class T> T max(T a, T b) { return a>b?a:b; }
void f(int a, int b, char c, char d) {
    int m1 = max(a,b);        // max(int a, int b)
    char m2 = max(c,d);       // max(char a, char b)
    int m3 = max(a,c);        // error: cannot generate max(int,char)
}
```

Adding the non-template function int max(int,int); to the example above would resolve the third call, by providing a function that could be called for max(a,c) after using the standard conversion of char to int for c. — end example]

3 [Example: Here is an example involving conversions on a function argument involved in template-argument deduction:
```
template<class T> struct B { /* ... */ };
template<class T> struct D : public B<T> { /* ... */ };
template<class T> void f(B<T>&);
void g(B<int>& bi, D<int>& di) {
    f(bi);        // f(B<int>)
    f(di);        // f((B<int>&)di)
}
```
— end example]

4 [Example: Here is an example involving conversions on a function argument not involved in template-parameter deduction:

143 The parameters of function template specializations contain no template parameter types. The set of conversions allowed on deduced arguments is limited, because the argument deduction process produces function templates with parameters that either match the call arguments exactly or differ only in ways that can be bridged by the allowed limited conversions. Non-deduced arguments allow the full range of conversions. Note also that 16.3.3 specifies that a non-template function will be given preference over a template specialization if the two are otherwise equally good candidates for an overload match.