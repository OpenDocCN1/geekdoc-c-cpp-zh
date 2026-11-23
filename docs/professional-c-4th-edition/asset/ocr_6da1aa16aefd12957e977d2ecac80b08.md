# VARIABLE TEMPLATES

In addition to class templates, class method templates, and function templates, C++14 adds the ability to write variable templates. The syntax is as follows:

```
template <typename T>
constexpr T pi = T(3.141592653589793238462643383279502884);
```

This is a variable template for the value of pi. To get pi in a certain type, you use the following syntax:

```
float piFloat = pi<float>;
long double piLongDouble = pi<long double>;
```

You will always get the closest value of pi representable in the requested type. Just like other types of templates, variable templates can also be specialized.

# SUMMARY

This chapter started a discussion on using templates for generic programming. You saw the syntax on how to write templates and examples where templates are really useful. It explained how to write class templates, how to organize your code in different files, how to use template parameters, and how to templatize methods of a class. It further discussed how to use class template specialization to write special implementations of a template where the template parameters are replaced with specific arguments. The chapter finished with an explanation of function templates and variable templates.

Chapter 22 continues the discussion on templates with some more advanced features such as variadic templates and metaprogramming.