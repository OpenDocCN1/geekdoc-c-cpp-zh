# 11.4.5 The Type of a Lambda

To allow for optimized versions of lambda expressions, the type of a lambda expression is not defined. However, it is defined to be the type of a function object in the style presented in §11.4.1.

This type, called the closure type, is unique to the lambda, so no two lambdas have the same type.

Had two lambdas had the same type, the template instantiation mechanism might have gotten con-ptg10564057

fused. A lambda is of a local class with a constructor and a const member function operator(). In addition to using a lambda as an argument, we can use it to initialize a variable declared auto or std::function<R(AL)> where R is the lambda's return type and AL is its argument list of types (§3.3.3.3).

For example, I might try to write a lambda to reverse the characters in a C-style string: auto rev = [&rev](char* b, char* e)

```
{ if (1<e-b) { swap(*b, *--e); rev(++b,e); } };
```

```
// error
```

However, that's not possible because I cannot use an auto variable before its type has been deduced.

Instead, I can introduce a name and then use it:

```
void f(string& s1, string& s2)
{
function<void(char* b, char* e)> rev =
[&](char* b, char* e) { if (1<e-b) { swap(*b, *--e); rev(++b,e); } };
```