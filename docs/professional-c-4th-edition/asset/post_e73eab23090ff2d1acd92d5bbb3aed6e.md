
## Variable Number of Mixin Classes

Parameter packs can be used almost everywhere. For example, the following code uses a parameter pack to define a variable number of mixin classes for MyClass. Chapter 5 discusses the concept of mixin classes.

```cpp
class Mixin1
{
    public:
        Mixin1(int i) : mValue(i) {}
        virtual void Mixin1Func() { cout << "Mixin1: " << mValue << endl; }
    private:
        int mValue;
};

class Mixin2
{
    public:
        Mixin2(int i) : mValue(i) {}
        virtual void Mixin2Func() { cout << "Mixin2: " << mValue << endl; }
    private:
        int mValue;
};

template<typename... Mixins>
class MyClass : public Mixins...
{
    public:
        MyClass(const Mixins&... mixins) : Mixins(mixins)... {}
        virtual ~MyClass() = default;
};
```

This code first defines two mixin classes: Mixin1 and Mixin2. They are kept pretty simple for this example. Their constructor accepts an integer, which is stored, and they have a function to print information about that specific instance of the class. The MyClass variadic template uses a parameter pack typename... Mixins to accept a variable number of mixin classes. The class then inherits from all those mixin classes and the constructor accepts the same number of arguments to initialize each inherited mixin class. Remember that the ... expansion operator basically takes what is on the left of the operator and repeats it for every template parameter in the pack, separated by commas.

The class can be used as follows:

```cpp
MyClass<Mixin1, Mixin2> a(Mixin1(11), Mixin2(22));
a.Mixin1Func();
a.Mixin2Func();

MyClass<Mixin1> b(Mixin1(33));
b.Mixin1Func();
//b.Mixin2Func(); // Error: does not compile.

MyClass<> c;
//c.Mixin1Func(); // Error: does not compile.
//c.Mixin2Func(); // Error: does not compile.
```

When you try to call Mixin2Func() on b, you will get a compilation error because b is not inheriting from the Mixin2 class. The output of this program is as follows:

```
Mixin1: 11
Mixin2: 22
Mixin1: 33
```

## Folding Expressions

C++17 adds supports for so-called folding expressions. This makes working with parameter packs in variadic templates much easier. The following table lists the four types of folds that are supported. In this table, $\Theta$ can be any of the following operators: + - * / % ^ & | << >> += -= *= /= %= ^= &= |= <<= >>= == != < <= > >= && || .* ,* ->*

| NAME | EXPRESSION | IS EXPANDED TO |
|------|------------|----------------|
| Unary right fold | (pack $\Theta$ ...) | pack$_0$ $\Theta$ (... $\Theta$ (pack$_{n-1}$ $\Theta$ pack$_n$)) |
| Unary left fold | (... $\Theta$ pack) | ((pack$_0$ $\Theta$ pack$_1$) $\Theta$ ... $\Theta$ pack$_n$) |
| Binary right fold | (pack $\Theta$ ... $\Theta$ init) | pack$_0$ $\Theta$ (... $\Theta$ (pack$_{n-1}$ $\Theta$ (pack$_n$ $\Theta$ init))) |
| Binary left fold | (init $\Theta$ ... $\Theta$ pack) | (((init $\Theta$ pack$_0$) $\Theta$ pack$_1$) $\Theta$ ...) $\Theta$ pack$_n$ |

Let's look at some examples. Earlier, the processValues() function template was defined recursively as follows:

```cpp
void processValues() { /* Nothing to do in this base case. */ }
template<typename T1, typename... Tn>
void processValues(T1 arg1, Tn... args)
{
    handleValue(arg1);
    processValues(args...);
}
```

Because it was defined recursively, it needs a base case to stop the recursion. With folding expressions, this can be implemented with a single function template using a unary right fold, where no base case is needed:

```cpp
template<typename... Tn>
void processValues(const Tn&... args)
{
    (handleValue(args), ...);
}
```

Basically, the three dots in the function body trigger folding. That line is expanded to call handleValue() for each argument in the parameter pack, and each call to handleValue() is separated by a comma. For example, suppose args is a parameter pack with three arguments, a1, a2, and a3. The expansion of the unary right fold then becomes as follows:

```cpp
(handleValue(a1), (handleValue(a2), handleValue(a3)));
```

Here is another example. The printValues() function template writes all its arguments to the console, separated by newlines.

```cpp
template<typename... Values>
void printValues(const Values&... values)
{
    ((cout << values << endl), ...);
}
```

Suppose that values is a parameter pack with three arguments, v1, v2, and v3. The expansion of the unary right fold then becomes as follows:

```cpp
((cout << v1 << endl), (cout << v2 << endl), (cout << v3 << endl));
```

You can call printValues() with as many arguments as you want, as shown here:

```cpp
printValues(1, "test", 2.34);
```

In these examples, the folding is used with the comma operator, but it can be used with almost any kind of operator. For example, the following code defines a variadic function template using a binary left fold to calculate the sum of all the values given to it. A binary left fold always requires an Init value (see the overview table earlier), so sumValues() has two template type parameters: a normal one to specify the type of Init, and a parameter pack which can accept 0 or more arguments.

```cpp
template<typename T, typename... Values>
double sumValues(const T& init, const Values&... values)
{
    return (init + ... + values);
}
```

Suppose that values is a parameter pack with three arguments, v1, v2, and v3. Here is the expansion of the binary left fold in that case:

```cpp
return (((init + v1) + v2) + v3);
```

The sumValues() function template can be used as follows:

```cpp
cout << sumValues(1, 2, 3.3) << endl;
cout << sumValues(1) << endl;
```

The template requires at least one argument, so the following does not compile:

```cpp
cout << sumValues() << endl;
```

## METAPROGRAMMING

This section touches on template metaprogramming. It is a very complicated subject and there are books written about it explaining all the little details. This book doesn't have the space to go into all of these details. Instead, this section explains the most important concepts, with the aid of a couple of examples.

The goal of template metaprogramming is to perform some computation at compile time instead of at run time. It is basically a programming language on top of C++. The following section starts the discussion with a simple example that calculates the factorial of a number at compile time and makes the result available as a simple constant at run time.

### Factorial at Compile Time

Template metaprogramming allows you to perform calculations at compile time instead of at run time. The following code is a small example that calculates the factorial of a number at compile time. The code uses template recursion, explained earlier in this chapter, which requires a recursive template and a base template to stop the recursion. By mathematical definition, the factorial of 0 is 1, so that is used as the base case.

```cpp
template<unsigned char f>
class Factorial
{
public:
    static const unsigned long long val = (f * Factorial<f - 1>::val);
};

template<>
class Factorial<0>
{
public:
    static const unsigned long long val = 1;
};

int main()
{
    cout << Factorial<6>::val << endl;
    return 0;
}
```

This calculates the factorial of 6, mathematically written as 6!, which is 1x2x3x4x5x6 or 720.

> NOTE It is important to keep in mind that the factorial calculation is happening at compile time. At run time, you simply access the compile-time calculated value through ::val, which is just a static constant value.

For this specific example of calculating the factorial of a number at compile time, you don't necessarily need to use template metaprogramming. Since the introduction of constexpr, it can be written as follows without any templates, though the template implementation still serves as a good example on how to implement recursive templates.

```cpp
constexpr unsigned long long factorial(unsigned char f)
{
    if (f == 0) {
        return 1;
    } else {
        return f * factorial(f - 1);
    }
}
```

If you call this version as follows, the value is calculated at compile time:

```cpp
constexpr auto f1 = factorial(6);
```

However, you have to be careful not to forget the constexpr in this statement. If, instead, you write the following, then the calculation happens at run time!

```cpp
auto f1 = factorial(6);
```

You cannot make such a mistake with the template metaprogramming version; that one always happens at compile time.

## Loop Unrolling

A second example of template metaprogramming is to unroll loops at compile time instead of executing the loop at run time. Note that loop unrolling should only be done when you really need it, because the compiler is usually smart enough to unroll loops that can be unrolled for you.

This example again uses template recursion because it needs to do something in a loop at compile time. On each recursion, the Loop template instantiates itself with i-1. When it hits 0, the recursion stops.

```cpp
template<int i>
class Loop
{
public:
    template <typename FuncType>
    static inline void Do(FuncType func) {
        Loop<i - 1>::Do(func);
        func(i);
    }
};

template<>
class Loop<0>
{
public:
    template <typename FuncType>
    static inline void Do(FuncType /* func */) {}
};
```

The Loop template can be used as follows:

```cpp
void DoWork(int i) { cout << "DoWork(" << i << ")" << endl; }

int main()
{
    Loop<3>::Do(DoWork);
}
```

This code causes the compiler to unroll the loop and to call the function DoWork() three times in a row. The output of the program is as follows:

```
DoWork(1)
DoWork(2)
DoWork(3)
```
