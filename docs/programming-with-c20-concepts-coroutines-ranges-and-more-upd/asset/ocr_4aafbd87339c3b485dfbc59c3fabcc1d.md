# Concepts vs concepts vs concepts

This chapter comes with an additional challenge. The language feature we will discuss in this chapter is called Concepts. We can also define a concept ourselves, and there is a concept key-word. When I refer to the feature itself, it is spelled with a capital C, Concepts. The lowercase version is used when I refer to a single concept definition, and the code-font version concept refers to the keyword.

# 1.1 Programming before Concepts

Let's consider a simple generic Add function. This function should be able to add an arbitrary number of values passed to it and return the result. Much like this:

```
const int x = Add(2,3,4,5);
const int y = Add(2,3);
const int z = Add(2, 3.0);  A This should not compile
```

While the first two calls to Add, x and y, are fine, the third call should result in a compile error. With A we are looking at implicit conversions, namely a promotion from int to double because of 3.0. Implicit conversions can be a good thing, but in this case, I prefer explicitness over the risk of loss of precision. Here Add should only accept an arbitrary number of values of the same data type.

To make the implementation a little more challenging, let's say that we don't want a static_assert in Add, which checks that all parameters are of the same type. We would like to have the option of providing an overload to Add that could handle certain cases of integer promotions.

We start with an implementation in C++11 to see the power of Concepts. For the implementation of Add, we obviously need a variadic function template as well as a couple of helpers. The implementation I present here requires two helpers, are_same_v and first_arg_t. You can see the implementation in Listing 1.1.

```
template<typename T, typename... Ts>
constexpr inline bool are_same_v =
std::conjunction_v<std::is_same<T, Ts>...>;
template<typename T, typename...>
```