
## Inheritance versus Specialization

Some programmers find the distinction between template inheritance and template specialization confusing. The following table summarizes the differences:

| | INHERITANCE | SPECIALIZATION |
|---|---|---|
| Reuses code? | Yes: Subclasses contain all superclass members and methods. | No: You must rewrite all code in the specialization. |
| Reuses name? | No: The subclass name must be different from the superclass name. | Yes: The specialization must have the same name as the original. |
| Supports polymorphism? | Yes: Objects of the subclass can stand in for objects of the superclass. | No: Each instantiation of a template for a type is a different type. |

> Use inheritance for extending implementations and for polymorphism. Use specialization for customizing implementations for particular types.

## C++11 Template Aliases

Chapter 19 introduces the concept of a typedef. It allows you to give another name to specific types.

For example, you could write the following typedef:

```
typedef int MyInt;
```

With the preceding typedef you have given another name to type int allowing you to define integers using type MyInt instead of int as follows:

```
MyInt i = 123;
```

Of course, the original type int still exists and can still be used as type specification. Similarly, you could use a typedef to give another name to a templatized class. However, C++ requires you to specify concrete types for each template type. An example will make it clearer. Suppose you have the following class using templates:

```
template<typename T1, typename T2>
class MyTemplateClass { /* ... */ };
```

If you want to use a typedef to define another name for MyTemplateClass, you have to give concrete types for T1 and T2. For example:

```
typedef MyTemplateClass<int, double> OtherName;
```

Specifying only one of the types, like the following example, is not valid in C++:

```
template<typename T1>
typedef MyTemplateClass<T1, double> OtherName; // Error
```

C++11 removes this limitation by introducing *template aliases*, which can be used as follows:

```
template<typename T1>
using OtherName = MyTemplateClass<T1, double>;
```

Pay special attention to the syntax. The new type name OtherName should be at the beginning with the template alias syntax, while it should be at the end for the typedef syntax. This template/type alias syntax can be used to replace the earlier typedef syntax, whether a template is involved or not. For example:

```
using MyInt = int;
```

This is exactly the same as:

```
typedef int MyInt;
```

## C++11 Alternative Function Syntax

The *alternative function syntax* is discussed in Chapter 9 and is mentioned again here because it is a very useful C++11 feature in combination with templates. The problem solved with the alternative function syntax is that you don't always know the exact return type at the beginning of your function prototype. Take the following templatized function as example:

```
template<typename Type1, typename Type2>
RetType myFunc(const Type1& t1, const Type2& t2) {return t1 + t2;}
```

In this example, RetType should be the type of the expression t1+t2, which isn't known yet at the beginning of the prototype line. t1 and t2 became known once the semantic analyzer reaches the end of the parameter list. Chapter 1 introduces the C++11 decltype feature. decltype(T) returns the type of its argument T. With this knowledge, you might try to solve the previous return type issue by using the decltype feature as follows:

```
template<typename Type1, typename Type2>
decltype(t1+t2) myFunc(const Type1& t1, const Type2& t2) {return t1 + t2;}
```

Unfortunately, this is also not valid in C++11 because t1 and t2 are still not yet defined when the compiler is parsing decltype(t1+t2).

C++11 solves this problem with the alternative function syntax as follows. Note that in the new syntax, the return type is specified after the parameter list, hence the names of the parameters (and their types, and consequently the type t1+t2) are known:

```
template<typename Type1, typename Type2>
auto myFunc(const Type1& t1, const Type2& t2) -> decltype(t1+t2)
{
    return t1 + t2;
}
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_740_0.png)

> The auto keyword here instructs the compiler that the prototype is using the alternative function syntax, which is a completely different meaning than the auto keyword that is introduced in Chapter 1 to let the compiler automatically deduce the type of an expression.

## FUNCTION TEMPLATES

You can also write templates for stand-alone functions. For example, you could write a generic function to find a value in an array and return its index:

```
static const size_t NOT_FOUND = (size_t)(-1);
template <typename T>
size_t Find(T& value, T* arr, size_t size)
{
    for (size_t i = 0; i < size; i++) {
        if (arr[i] == value) {
            return i; // Found; return the index
        }
    }
    return NOT_FOUND; // Failed to find it; return NOT_FOUND
}
```

Code snippet from FunctionTemplateFindTemplate.cpp

The Find() function template can work on arrays of any type. For example, you could use it to find the index of an int in an array of ints or a SpreadsheetCell in an array of SpreadsheetCells.

You can call the function in two ways: explicitly specifying the type with angle brackets or omitting the type and letting the compiler deduce it from the arguments. Here are some examples:

```
int x = 3;
int intArr[] = { 1, 2, 3, 4};
size_t sizeIntArr = sizeof(intArr) / sizeof(int);
size_t res = -1;
res = Find(x, intArr, sizeIntArr); // calls Find<int> by deduction
res = Find<int>(x, intArr, sizeIntArr); // calls Find<int> explicitly
if (res != NOT_FOUND)
    cout << res << endl;
else
    cout << "Not found" << endl;

double d1 = 5.6, dArr[] = { 1.2, 3.4, 5.7, 7.5};
size_t sizeDoubleArr = sizeof(dArr) / sizeof(double);
res = Find(d1, dArr, sizeDoubleArr); // calls Find<double> by deduction
res = Find<double>(d1, dArr, sizeDoubleArr); // calls Find<double> explicitly
if (res != NOT_FOUND)
    cout << res << endl;
else
    cout << "Not found" << endl;
```

//res = Find(x, dArr, sizeDoubleArr); // DOES NOT COMPILE!
// Arguments are different types.
SpreadsheetCell ci(10), c2(2);
SpreadsheetCell c2Arr[] = { SpreadsheetCell(4), SpreadsheetCell(10) };
size_t size2Arr = sizeof(c2Arr) / sizeof(SpreadsheetCell);
res = Find(ci, c2Arr, size2Arr);
res = Find<SpreadsheetCell>(ci, c2Arr, size2Arr);

Code snippet from FunctionTemplate\FindTemplate.cpp

Like class templates, function templates can take non-type parameters. For brevity, only an example of a type parameter for function templates is shown.

> The C++ standard library provides a templatized `find()` function that is much more powerful than the one above. See Chapter 13 for details.

### Function Template Specialization

Just as you can specialize class templates, you can specialize function templates. For example, you might want to write a `Find()` function for `char*` C-style strings that compares them with `strcmp()` instead of `operator==`. Here is a specialization of the `Find()` function to do this:

![](img/54b594caaf7430c479dc1b5dd490a4e6_742_0.png)

```
template<>
size_t Find<char*>(char* value, char** arr, size_t size)
{
    cout << "Specialization" << endl;
    for (size_t i = 0; i < size; i++) {
        if (strcmp(arr[i], value) == 0) {
            return i; // Found it; return the index
        }
    }
    return NOT_FOUND; // Failed to find it; return NOT_FOUND
}
```

Code snippet from FunctionTemplate\FindTemplateSpecialization.cpp

You can omit the `<char*>` in the function name when the parameter type can be deduced from the arguments, making your prototype look like this:

```
template<>
size_t Find(char* value, char** arr, size_t size)
```

However, the deduction rules are tricky when you involve overloading as well (see next section), so, in order to avoid mistakes, it's better to note the type explicitly.
