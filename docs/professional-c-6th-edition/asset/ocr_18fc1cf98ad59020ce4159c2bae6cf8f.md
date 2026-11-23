# Templated Lambda Expressions

Templated lambda expressions allow you to get easier access to type information of parameters of generic lambda expressions. For example, suppose you have a lambda expression that requires a vector to be passed as an argument. However, the type of elements in the vector can be anything; hence, it’s a generic lambda expression using auto for its parameter. The body of the lambda expression wants to figure out what the type of the elements in the vector is. Without templated lambda expressions, this could be done using decltype() and the std::decay_t type trait. Type traits are explained in Chapter 26, “Advanced Templates,” but those details are not important to grasp the benefits of templated lambda expressions. It suffices to know that decay_t removes, among other things, any const and reference qualifications from a type. Here is the generic lambda expression:

```
auto lambda = [](const auto& values) {
    using V = decay_t<decltype(values)>; // The real type of the vector.
    using T = typename V::value_type; // The type of the elements of the vector.
    T someValue {};
};
```

You can call this lambda expression as follows:

```
vector values { 1, 2, 100, 5, 6 };
lambda(values);
```

Using decltype() and decay_t is rather convoluted. A templated lambda expression makes this much easier. The following lambda expression forces its parameter to be a vector but still uses a template type parameter for the vector’s element type:

```
auto lambda = [] <typename T> (const vector<T>& values) {
    T someValue {};
};
```

Another use of templated lambda expressions is if you want to put certain restrictions on generic lambda expressions. For example, suppose you have the following generic lambda expression:

```
[] (const auto& value1, const auto& value2) { /* ... */ }
```

This lambda expression accepts two parameters, and the compiler deduces the type of each parameter automatically. Since the type of both parameters is deduced separately, the type of value1 and value2 could be different. If you want to restrict this and want both parameters to have the same type, you can turn this into a templated lambda expression:

```
[] <typename T> (const T& value1, const T& value2) { /* ... */ }
```

You can also put constraints on the template types by adding a requires clause, discussed in Chapter 12. Here’s an example:

```
[] <typename T> (const T& value1, const T& value2) requires integral<T> { /* ... */ }
```

# Lambda Expressions as Return Type

By using std::function, discussed earlier in this chapter, lambda expressions can be returned from functions. Take a look at the following definition: