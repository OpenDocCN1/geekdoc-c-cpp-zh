Now, you can write code like this:

```
```cpp
NDGrid<int, 3> my3DGrid { 4 };
my3DGrid[2] [2] [2] = 5;
my3DGrid[1] [1] [1] = 5;
printIn("{}", my3DGrid[2] [2] [2]);
```
```

To avoid the code duplication between the primary template and the specialization, you could pull the duplicate code out into a base class and then derive both the primary template and the specialization from that base class; but in this small example, the overhead added by that technique would outweigh the savings.

# VARIADIC TEMPLATES

Normal templates can take only a fixed number of template parameters. Variadic templates can take a variable number of template parameters. For example, the following code defines a template that can accept any number of template parameters, using a parameter pack called Types:

```
```cpp
template <typename... Types>
class MyVariadicTemplate { };
```
```

> NOTE The three dots following typename are not an error. This is the syntax to define a parameter pack for variadic templates. A parameter pack is something that can accept a variable number of arguments.

You can instantiate MyVariadicTemplate with any number of template arguments, as in this example:

```
```cpp
MyVariadicTemplate<int> instance1;
MyVariadicTemplate<string, double, vector<int>> instance2;
```
```

It can even be instantiated with zero template arguments:

```
```cpp
MyVariadicTemplate<> instance3;
```
```

To disallow instantiating a variadic template with zero template arguments, you can write the template as follows:

```
```cpp
template <typename T1, typename... Types>
class MyVariadicTemplate { };
```
```

With this definition, trying to instantiate MyVariadicTemplate with zero template arguments results in a compilation error.

It is not possible to directly iterate over the arguments given to a variadic template. The only way you can do this is with the aid of template recursion or fold expressions. The following sections show examples of both.