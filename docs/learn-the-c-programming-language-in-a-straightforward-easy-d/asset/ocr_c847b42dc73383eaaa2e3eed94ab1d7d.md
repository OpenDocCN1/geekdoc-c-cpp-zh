# CHAPTER 5

# Types

Every entity has a type. What is a type? A type is a set of possible values and operations. Instances of types are called objects. An object is some region in memory that has a value of particular type (not to be confused with an instance of a class which is also called object).

# 5.1 Fundamental Types

C++ has some built-in types. We often refer to them as fundamental types. A declaration is a statement that introduces a name into a current scope.

# 5.1.1 Boolean

Let us declare a variable b of type bool. This type holds values of true and false.

```
```cpp
int main()
{
    bool b;
}
```
```

This example declares a variable b of type bool. And that is it. The variable is not initialized, no value has been assigned to it at the time of construction. To initialize a variable, we use an assignment operator = followed by an initializer:

```
```cpp
int main()
{
    bool b = true;
}
```
```