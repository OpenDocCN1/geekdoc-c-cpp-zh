
## 继承与特化

一些程序员觉得模板继承与模板特化之间的区别令人困惑。下表总结了它们的差异。

| | 继承 | 特化 |
|---|---|---|
| 复用代码？ | 是：派生类包含所有基类数据成员和方法。 | 否：你必须在特化中重写所有所需代码。 |
| 复用名称？ | 否：派生类名称必须与基类名称不同。 | 是：特化必须与原始模板具有相同的名称。 |
| 支持多态性？ | 是：派生类的对象可以充当基类对象。 | 否：针对某种类型的每个模板实例化都是不同的类型。 |

> **注意** 使用继承来扩展实现和实现多态性。
> 使用特化来为特定类型定制实现。

## 别名模板

第 11 章介绍了类型别名和 `typedef` 的概念。它们允许你为特定类型指定其他名称。为了刷新你的记忆，例如，你可以编写以下类型别名来为类型 `int` 指定第二个名称：

```
using MyInt = int;
```

同样，你可以使用类型别名为模板化类指定另一个名称。假设你有以下类模板：

```
template<typename T1, typename T2>
class MyTemplateClass { /* ... */ };
```

你可以定义以下类型别名，在其中指定类模板的两个类型参数：

```
using OtherName = MyTemplateClass<int, double>;
```

也可以使用 `typedef` 来代替这种类型别名。

也可以只指定某些类型，并将其他类型保留为模板类型参数。这称为别名模板。例如：

```
template<typename T1>
using OtherName = MyTemplateClass<T1, double>;
```

这是使用 `typedef` 无法实现的。

## 函数模板

你也可以为独立函数编写模板。例如，你可以编写一个泛型函数来在数组中查找值并返回其索引：

```
static const size_t NOT_FOUND = static_cast<size_t>(-1);

template <typename T>
size_t Find(const T& value, const T* arr, size_t size)
{
    for (size_t i = 0; i < size; i++) {
        if (arr[i] == value) {
            return i; // Return the index
        }
    }
    return NOT_FOUND; // Failed to find it; return NOT_FOUND
}
```

> **注意** 当然，当找不到元素时，不返回某种哨兵值（例如 NOT_FOUND），你可以将此代码重写为返回 `std::optional<size_t>` 而不是 `size_t`。这将是一个练习使用 `std::optional` 的有趣练习。

Find() 函数模板可以用于任何类型的数组。例如，你可以使用它来查找 int 数组中 int 的索引，或 SpreadsheetCell 数组中 SpreadsheetCell 的索引。

你可以用两种方式调用该函数：使用尖括号显式指定类型参数，或省略类型并让编译器从参数中推导类型参数。以下是一些示例：

```
int myInt = 3, intArray[] = {1, 2, 3, 4};
const size_t sizeIntArray = std::size(intArray);

size_t res;
res = Find(myInt, intArray, sizeIntArray); // calls Find<int> by deduction
res = Find<int>(myInt, intArray, sizeIntArray); // calls Find<int> explicitly
if (res == NOT_FOUND)
    cout << res << endl;
else
    cout << "Not found" << endl;

double myDouble = 5.6, doubleArray[] = {1.2, 3.4, 5.7, 7.5};
const size_t sizeDoubleArray = std::size(doubleArray);

// calls Find<double> by deduction
res = Find(myDouble, doubleArray, sizeDoubleArray);
// calls Find<double> explicitly
res = Find<double>(myDouble, doubleArray, sizeDoubleArray);
if (res == NOT_FOUND)
    cout << res << endl;
else
    cout << "Not found" << endl;

//res = Find(myInt, doubleArray, sizeDoubleArray); // DOES NOT COMPILE!
// calls Find<double> explicitly, // Arguments are different types.
res = Find<double>(myInt, doubleArray, sizeDoubleArray);

SpreadsheetCell cell1(10), cellArray[] = {SpreadsheetCell(4), SpreadsheetCell(10)};
const size_t sizeCellArray = std::size(cellArray);
res = Find(cell1, cellArray, sizeCellArray);
res = Find<SpreadsheetCell>(cell1, cellArray, sizeCellArray);
```

Find() 函数的前一个实现要求将数组大小作为参数之一。有时编译器知道数组的确切大小，例如，对于基于栈的数组。能够使用此类数组调用 Find() 而无需传递数组大小将很不错。这可以通过添加以下函数模板来实现。该实现只是将调用转发到前一个 Find() 函数模板。这也表明函数模板可以接受非类型参数，就像类模板一样。

```
template <typename T, size_t N>
size_t Find(const T& value, const T(&arr)[N])
{
return Find(value, arr, N);
}
```

此版本 Find() 的语法看起来有点奇怪，但其用法很简单，如以下示例所示：

```
int myInt = 3, intArray[] = {1, 2, 3, 4};
size_t res = Find(myInt, intArray);
```

与类模板方法定义一样，函数模板定义（不仅仅是原型）必须可供使用它们的所有源文件访问。因此，如果多个源文件使用它们，你应该将定义放在头文件中，或使用本章前面讨论过的显式实例化。

函数模板的模板参数可以有默认值，就像类模板一样。

> **注意** C++ 标准库提供了一个比此处所示的 Find() 函数模板更强大的模板化 `std::find()` 函数。有关详细信息，请参见第 18 章。

## 函数模板特化

正如你可以特化类模板一样，你也可以特化函数模板。例如，你可能希望为 const char* C 风格字符串编写一个 Find() 函数，使用 strcmp() 而不是 operator== 来比较它们。以下是为此目的特化的 Find() 函数：

```
template<>
size_t Find<const char*>(const char* const& value,
const char* const* arr, size_t size)
{
    for (size_t i = 0; i < size; i++) {
        if (strcmp(arr[i], value) == 0) {
            return i; // Found it; return the index
        }
    }
    return NOT_FOUND; // Failed to find it; return NOT_FOUND
}
```

当参数类型可以从参数中推导时，你可以省略函数名中的 `<const char*>`，使你的原型如下所示：

```
template<>
size_t Find(const char* const& value, const char* const* arr, size_t size)
```

但是，当涉及重载时，推导规则比较棘手（参见下一节），因此，为了避免错误，最好显式指定类型。

虽然特化的 find() 函数可以将其第一个参数改为仅 const char* 而不是 const char* const&，但最好保持参数与函数非特化版本平行，以便推导规则能够正常工作。

你可以按以下方式使用此特化：

```
const char* word = "two";
const char* words[] = {"one", "two", "three", "four"};
const size_t sizeWords = std::size(words);
size_t res;
// Calls const char* specialization
res = Find<const char*>(word, words, sizeWords);
// Calls const char* specialization
res = Find(word, words, sizeWords);
```

## 函数模板重载

你还可以用非模板函数重载函数模板。例如，与其为 const char* 编写 Find() 模板特化，不如编写一个适用于 const char* 的非模板 Find() 函数：

```
size_t Find(const char* const& value, const char* const* arr, size_t size)
{
    for (size_t i = 0; i < size; i++) {
        if (strcmp(arr[i], value) == 0) {
            return i; // Found it; return the index
        }
    }
    return NOT_FOUND; // Failed to find it; return NOT_FOUND
}
```

此函数的行为与前一节中的特化版本相同。但是，调用它的规则不同：

```
const char* word = "two";
const char* words[] = {"one", "two", "three", "four"};
const size_t sizeWords = std::size(words);
size_t res;
```
