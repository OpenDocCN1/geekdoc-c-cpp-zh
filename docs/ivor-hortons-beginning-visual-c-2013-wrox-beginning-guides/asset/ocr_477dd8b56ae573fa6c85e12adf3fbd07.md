class keyword before the `T` indicates that the `T` is the type parameter for this template, `class` being the generic term for type. Later in the book, you will see that defining a class is essentially defining your own data type. Consequently, you have fundamental types in C++, such as type `int` and type `char`, and you also have the types that you define yourself. You can use the keyword `typename` instead of `class` to identify the parameters in a function template, in which case, the template definition would look like this:

```
template<typename T> T max(const T x[], const size_t len)
{
    T maximum [x[0]];
    for(size_t i {1}); i < len; i++)
        if (maximum < x[i])
            maximum = x[i];
    return maximum;
}
```

Some programmers prefer to use the `typename` keyword as the `class` keyword tends to connote a user-defined type, whereas `typename` is more neutral and, therefore, is more readily understood to imply fundamental types as well as user-defined types. In practice, you’ll see both used widely.

Wherever `T` appears in the definition of a function template, it is replaced by the specific type argument, such as `long`, that you supply when you create an instance of the template. If you try this out manually by plugging in `long` in place of `T` in the template, you’ll see that this generates a perfectly satisfactory function for calculating the maximum value from an array of type `long`:

```
long max(const long x[], const size_t len)
{
    long maximum [x[0]];
    for(size_t i {1}; i < len; i++)
        if (maximum < x[i])
            maximum = x[i];
    return maximum;
}
```

The creation of a particular function instance is referred to as _instantiation_. Each time you use `max()` in your program, the compiler checks to see if a function corresponding to the type of arguments that you have used in the function call already exists. If the function required does not exist, the compiler creates one by substituting the argument type that you have used in your function call in place of the parameter `T` throughout the template definition.

NOTE The compiler will only process a template definition if you use it in your code. This means that errors in the template will not be identified if you don’t use it.

You could exercise the template for the `max()` function with the same `main()` function that you used in the previous example.