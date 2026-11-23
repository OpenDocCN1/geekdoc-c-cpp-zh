# # Type Aliases

A type alias provides a new name for an existing type declaration. You can think of a type alias as syntax for introducing a synonym for an existing type declaration without creating a new type. The following gives a new name, `IntPtr`, to the `int*` type declaration:

```
```cpp
using IntPtr = int*;
```
```

You can use the new type name and the definition it aliases interchangeably. For example, the following two lines are valid:

```
```cpp
int* p1;
IntPtr p2;
```
```

Variables created with the new type name are completely compatible with those created with the original type declaration. So, it is perfectly valid, given these definitions, to write the following, because they are not just "compatible" types, they are the same type:

```
```cpp
p1 = p2;
p2 = p1;
```
```

The most common use for type aliases is to provide manageable names when the real type declarations become too unwieldy. This situation commonly arises with templates. For example, Chapter 1 introduces the `std::vector` from the Standard Library. To declare a `vector` of `strings`, you need to declare it as the `std::vector<std::string>`. It's a templated class, and thus requires you to specify the template parameters any time you want to refer to the type of this `vector`. Templates are discussed in detail in Chapter 12. For declaring variables, specifying function parameters, and so on, you would have to write `std::vector<std::string>:`

```
```cpp
void processVector(const std::vector<std::string>& vec) { /* omitted */ }
```
```

```
```cpp
int main()
{
    std::vector<std::string> myVector;
    processVector(myVector);
    return 0;
}
```
```

With type aliases, you can create a shorter, more meaningful name:

```
```cpp
using StringVector = std::vector<std::string>;
```
```

```
```cpp
void processVector(const StringVector& vec) { /* omitted */ }
```
```

```
```cpp
int main()
{
    StringVector myVector;
    processVector(myVector);
    return 0;
}
```
```

Type aliases can include the scope qualifiers. The preceding example shows this by including the scope `std` for `StringVector`.