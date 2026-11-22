# 2.6 UNDERSTANDING TYPEDEF KEYWORD

In the C programming language, `typedef` is a keyword that allows you to create an alias for a data type. This can be particularly useful when working with complex data types such as structures or function pointers, as it allows you to simplify your code and make it more readable. In this chapter, we will explore the `typedef` keyword in detail and provide examples of its use.

# Basic Usage of typedef

The basic syntax of `typedef` is as follows:

```
typedef existing_type new_type_name;
```

Here's an example:

```
typedef int Integer;
```

In this example, `Integer` is now an alias for the `int` type. This means that you can use `Integer` anywhere you would normally use `int`:

```
Integer a = 5;
Integer b = 10;
```