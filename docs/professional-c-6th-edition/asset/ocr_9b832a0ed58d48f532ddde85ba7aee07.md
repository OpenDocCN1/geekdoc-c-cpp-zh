The compiler automatically transforms any lambda expression to a function object, also called *lambda closure*, with a unique, compiler-generated name. For the previous example, the lambda expression is translated to a function object that behaves like the following function object. Note that the function call operator is a `const` member function and has an `auto` return type to let the compiler automatically deduce the return type based on the body of the member function.

```
class CompilerGeneratedName
{
    public:
    auto operator()() const { println("Hello from Lambda"); }
};
```

The compiler-generated name of a lambda closure can be something exotic like `__Lambda_172a`. There is no way for you to figure out this name, but luckily, you don’t need to know its name.

A lambda expression can accept parameters. Parameters are specified between parentheses and multiple parameters are separated by commas, just as with normal functions. Here is an example using one parameter called `value`:

```
auto parametersLambda = [](int value){ println("The value is {}", value); };
parametersLambda(42);
```

If a lambda expression does not accept any parameters, you can either specify empty parentheses or simply omit them.

In the compiler-generated function object for this lambda expression, the parameters are simply translated to parameters for the overloaded function call operator:

```
class CompilerGeneratedName
{
    public:
    auto operator()(int value) const { println("The value is {}", value); }
};
```

A lambda expression can return a value. The return type is specified following an arrow, called a *trailing return type*. The following example defines a lambda expression accepting two parameters and returning their sum:

```
auto sumLambda = [](int a, int b) -> int { return a + b; };
int sum = sumLambda(11, 22);
```

The return type can be omitted, in which case the compiler deduces the return type of the lambda expression according to the same rules as for function return type deduction (see Chapter 1). In the previous example, the return type can be omitted as follows:

```
auto sumLambda = [](int a, int b){ return a + b; };
int sum = sumLambda(11, 22);
```

The closure for this lambda expression behaves as follows:

```
class CompilerGeneratedName
{
    public:
    auto operator()(int a, int b) const { return a + b; }
};
```