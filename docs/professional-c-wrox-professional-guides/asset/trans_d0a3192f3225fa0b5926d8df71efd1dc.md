

## 继承与特化

一些程序员发现模板继承与模板特化之间的区别令人困惑。下表总结了差异：

| | 继承 | 特化 |
|---|---|---|
| 重用代码？ | 是：子类包含所有超类成员和方法。 | 否：您必须在特化中重写所有代码。 |
| 重用名称？ | 否：子类名称必须与超类名称不同。 | 是：特化必须与原始名称相同。 |
| 支持多态性？ | 是：子类对象可以充当超类对象。 | 否：针对类型的每个模板实例化都是不同的类型。 |

> 使用继承来扩展实现和实现多态性。使用特化来为特定类型定制实现。

## C++11 模板别名

第19章介绍了typedef的概念。它允许您为特定类型指定另一个名称。

例如，您可以编写以下typedef：

```
typedef int MyInt;
```

使用上述typedef，您已为int类型指定了另一个名称，允许您使用类型MyInt而不是int来定义整数，如下所示：

```
MyInt i = 123;
```

当然，原始类型int仍然存在，仍可用作类型说明。同样，您可以使用typedef为模板化类指定另一个名称。但是，C++要求您为每个模板类型指定具体类型。一个示例将使其更清晰。假设您有以下使用模板的类：

```
template<typename T1, typename T2>
class MyTemplateClass { /* ... */ };
```

如果您想使用typedef为MyTemplateClass定义另一个名称，您必须为T1和T2提供具体类型。例如：

```
typedef MyTemplateClass<int, double> OtherName;
```

仅指定一种类型，如以下示例所示，在C++中无效：

```
template<typename T1>
typedef MyTemplateClass<T1, double> OtherName; // Error
```

C++11通过引入*模板别名*消除了这一限制，可按以下方式使用：

```
template<typename T1>
using OtherName = MyTemplateClass<T1, double>;
```

请特别注意语法。使用模板别名语法时，新类型名称OtherName应位于开头，而使用typedef语法时，它应位于末尾。无论是否涉及模板，此模板/类型别名语法都可用于替换早期的typedef语法。例如：

```
using MyInt = int;
```

这与以下内容完全相同：

```
typedef int MyInt;
```

## C++11 替代函数语法

*替代函数语法*在第9章中讨论，此处再次提及，因为它是与模板结合使用的非常有用的C++11特性。替代函数语法解决的问题是，您并不总是在函数原型开头就知道确切的返回类型。以下模板化函数为例：

```
template<typename Type1, typename Type2>
RetType myFunc(const Type1& t1, const Type2& t2) {return t1 + t2;}
```

在此示例中，RetType应为表达式t1+t2的类型，在原型行开头尚未知晓。一旦语义分析器到达参数列表末尾，t1和t2就已知晓。第1章介绍了C++11的decltype特性。decltype(T)返回其参数T的类型。基于此知识，您可能尝试使用decltype特性来解决之前的返回类型问题，如下所示：

```
template<typename Type1, typename Type2>
decltype(t1+t2) myFunc(const Type1& t1, const Type2& t2) {return t1 + t2;}
```

不幸的是，这在C++11中也无效，因为当编译器解析decltype(t1+t2)时，t1和t2仍未定义。

C++11通过替代函数语法解决了此问题，如下所示。请注意，在新语法中，返回类型在参数列表之后指定，因此参数名称（及其类型，进而包括类型t1+t2）是已知的：

```
template<typename Type1, typename Type2>
auto myFunc(const Type1& t1, const Type2& t2) -> decltype(t1+t2)
{
    return t1 + t2;
}
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_740_0.png)

> 此处的auto关键字指示编译器原型正在使用替代函数语法，这与第1章中引入的auto关键字（用于让编译器自动推导表达式类型）的含义完全不同。

## 函数模板

您也可以为独立函数编写模板。例如，您可以编写一个通用函数来在数组中查找值并返回其索引：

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

代码片段来自FunctionTemplateFindTemplate.cpp

Find()函数模板可用于任何类型的数组。例如，您可以使用它来查找int数组中int值的索引，或SpreadsheetCell数组中SpreadsheetCell的索引。

您可以通过两种方式调用该函数：使用尖括号显式指定类型，或省略类型并让编译器从参数中推导。以下是一些示例：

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

代码片段来自FunctionTemplate\FindTemplate.cpp

与类模板一样，函数模板可以接受非类型参数。为简洁起见，此处仅展示函数模板类型参数的一个示例。

> C++标准库提供了一个模板化的`find()`函数，其功能比上述函数强大得多。有关详细信息，请参见第13章。

### 函数模板特化

正如您可以特化类模板一样，您也可以特化函数模板。例如，您可能希望为`char*` C样式字符串编写一个`Find()`函数，使用`strcmp()`而不是`operator==`来比较它们。以下是为此目的特化的`Find()`函数：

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

代码片段来自FunctionTemplate\FindTemplateSpecialization.cpp

当参数类型可从参数中推导时，您可以在函数名称中省略`<char*>，使原型如下所示：

```
template<>
size_t Find(char* value, char** arr, size_t size)
```

但是，当涉及重载时（见下一节），推导规则很棘手，因此为了避免错误，最好显式指定类型。

