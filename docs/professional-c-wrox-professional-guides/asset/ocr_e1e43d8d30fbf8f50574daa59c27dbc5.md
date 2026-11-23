You can use the new type name and the definition it aliases interchangeably. For example, the following two lines are valid:

```
int* p1;
IntPtr p2;
```

Variables created with the new type name are completely compatible with those created with the original type declaration. So it is perfectly valid, given the above definitions, to write the following, because they are not just “compatible” types, they are the same type:

```
p1 = p2;
p2 = p1;
```

The most common use of `typedef`s is to provide manageable names when the real type declarations become too unwieldy. This situation commonly arises with templates. For example, Chapter 1 introduces the `std::vector` from the standard library. To declare a vector of strings, you need to declare it as `std::vector<std::string>`. It’s a templated class, and thus requires you to specify the template parameters anytime you want to refer to the type of this vector. Templates are discussed in detail in Chapter 19. For declaring variables, specifying function parameters, and so on, you would have to write `std::vector<std::string>:`

![](bbox=[0.1, 0.46, 0.145, 0.51])

```
void processVector(const std::vector<std::string>& vec) ( /* omitted */ )
int main()
{
    std::vector<std::string> myVector;
    return 0;
}

Code snippet from Typedefs\Typedefs.cpp
```

With a `typedef`, you can create a shorter, more meaningful, name:

![](bbox=[0.1, 0.645, 0.145, 0.695])

```
typedef std::vector<std::string> StringVector;
void processVector(const StringVector& vec) ( /* omitted */ )
int main()
{
    StringVector myVector;
    return 0;
}

Code snippet from Typedefs\Typedefs.cpp
```

`typedef`s can include the scope qualifiers. The preceding example shows this by including the scope `std` for `StringVector`.

The STL uses `typedef`s extensively to provide shorter names for types. For example, `string` is actually a `typedef` that looks like this:

```
typedef basic_string<char> string;
```