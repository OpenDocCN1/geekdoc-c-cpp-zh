# 8.2.2 Variable and constant declarations

The declaration of a variable or a constant specifies a name, a type, and optionally an initializer. For example:

```
int a;        // no initializer
double d = 7; // initializer using the = syntax
vector<int> vi(10); // initializer using the () syntax
```

You can find the complete grammar in The C++ Programming Language by Stroustrup or in the ISO C++ standard.

Constants have the same declaration syntax as variables. They differ in having const as part of their type and requiring an initializer:

```
const int x = 7;        // initializer using the = syntax
const int x2(9);        // initializer using the () syntax
const int y;            // error: no initializer
```

![](bbox=[0.1, 0.44, 0.14, 0.48])

The reason for requiring an initializer for a const is obvious: how could a const be a constant if it didn't have a value? It is almost always a good idea to initialize variables also; an uninitialized variable is a recipe for obscure bugs. For example:

```
void f(int z)
{
    int x;        // uninitialized
    // ... no assignment to x here ...
    x = 7;        // give x a value
    // ...
}
```

This looks innocent enough, but what if the first ... included a use of x? For example:

```
void f(int z)
{
    int x;        // uninitialized
    // ... no assignment to x here ...
    if (z>x) {
        // ...
    }
    // ...
    x = 7;        // give x a value
    // ...
}
```