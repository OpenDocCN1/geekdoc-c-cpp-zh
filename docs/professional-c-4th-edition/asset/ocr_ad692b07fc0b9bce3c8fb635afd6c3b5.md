Here is another example. The printValues() function template writes all its arguments to the console, separated by newlines.

```
template<typename... Values>
void printValues(const Values&... values)
{
    ((cout << values << endl), ...);
}
```

Suppose that values is a parameter pack with three arguments, v1, v2, and v3. The expansion of the unary right fold then becomes as follows:

```
((cout << v1 << endl), (cout << v2 << endl), (cout << v3 << endl));
```

You can call printValues() with as many arguments as you want, as shown here:

```
printValues(1, "test", 2.34);
```

In these examples, the folding is used with the comma operator, but it can be used with almost any kind of operator. For example, the following code defines a variadic function template using a binary left fold to calculate the sum of all the values given to it. A binary left fold always requires an Init value (see the overview table earlier), so sumValues() has two template type parameters: a normal one to specify the type of Init, and a parameter pack which can accept 0 or more arguments.

```
template<typename T, typename... Values>
double sumValues(const T& init, const Values&... values)
{
    return (init + ... + values);
}
```

Suppose that values is a parameter pack with three arguments, v1, v2, and v3. Here is the expansion of the binary left fold in that case:

```
return (((init + v1) + v2) + v3);
```

The sumValues() function template can be used as follows:

```
cout << sumValues(1, 2, 3.3) << endl;
cout << sumValues(1) << endl;
```

The template requires at least one argument, so the following does not compile:

```
cout << sumValues() << endl;
```

# METAPROGRAMMING

This section touches on template metaprogramming. It is a very complicated subject and there are books written about it explaining all the little details. This book doesn't have the space to go into all of these details. Instead, this section explains the most important concepts, with the aid of a couple of examples.

The goal of template metaprogramming is to perform some computation at compile time instead of at run time. It is basically a programming language on top of C++. The following section starts