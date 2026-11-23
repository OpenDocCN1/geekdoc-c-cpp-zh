You can simplify this enable_if implementation a lot by using constexpr if:

```
```cpp
template <typename T>
void callDoit(const T& t)
{
    if constexpr (is_base_of_v<IDoable, T>) {
        t.doit();
    } else {
        println("Cannot call doit()!");
    }
}
```
```

You cannot accomplish this using a normal if statement. With a normal if statement, both branches need to be compiled, and this will fail if you supply a type T that is not derived from IDoable. In that case, the statement t.doit() will fail to compile. However, with the constexpr if statement, if a type supplied is not derived from IDoable, then the statement t.doit() won't even be compiled.

Instead of using the is_base_of type trait, you can also use a requires expression; see Chapter 12. Here is an implementation of callDoit() using a requires expression to check whether the doit() member function can be called on object t.

```
```cpp
template <typename T>
void callDoit(const T& t)
{
    if constexpr (requires { t.doit(); }) {
        t.doit();
    } else {
        println("Cannot call doit()!");
    }
}
```
```

# Logical Operator Traits

There are three logical operator traits: conjunction, disjunction, and negation. Variable template endings, with _v, are available as well. These traits accept a variable number of template type arguments, and can be used to perform logical operations on type traits, as in this example:

```
```cpp
print("{} ", conjunction_v<is_integral<int>, is_integral<short>>);
print("{} ", conjunction_v<is_integral<int>, is_integral<double>>);
print("{} ", disjunction_v<is_integral<int>, is_integral<double>,
                         is_integral<short>>);
print("{} ", negation_v<is_integral<int>>);
```
```

The output is as follows:

```
true false true false
```

# Static Assertions

static_assert() allows certain conditions to be asserted at compile time. An assertion is something that needs to be true. If an assertion is false, the compiler issues an error. A call to static_assert()