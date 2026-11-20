

定义泛型函数的某些方面取决于后面章节中将要介绍的知识，但最终一切都会变得清晰。我将在此处对新内容提供最简要的解释，你将在书中后面部分学习详细信息。

## 定义泛型函数

你使用类型参数来定义泛型函数，这些类型参数在调用函数时会被实际类型替换。以下是泛型函数定义的示例：

```
generic<typename T> where T:IComparable
T MaxElement(array<T>^ x)
{
    T max(x[0]);
    for(int i = 1; i < x->Length; i++)
    {
        if(max->CompareTo(x[i]) < 0)
            max = x[i];
    }
    return max;
}
```

此泛型函数完成的工作与你在本章前面看到的原生 C++ 函数模板相同。第一行中的 `generic` 关键字标识其后内容为泛型规范，第一行将函数的类型参数定义为 `T`；尖括号之间的 `typename` 关键字表示其后的 `T` 是泛型函数中类型参数的名称，并且在使用泛型函数时，该类型参数会被实际类型替换。对于具有多个类型参数的泛型函数，参数名称位于尖括号之间，每个参数名称前均带有 `typename` 关键字，并用逗号分隔。

紧随右尖括号之后的 `where` 关键字引入了对 `T` 可能被替换为的实际类型的 `constraint`。此特定约束表示，任何要在泛型函数中替换 `T` 的类型都必须实现 `IComparable` 接口。你将在书中后面部分了解接口，但目前，我可以说这意味着该类型必须定义 `CompareTo()` 函数，以允许比较该类型的两个对象。如果没有此约束，编译器将不知道要替换 `T` 的类型支持哪些操作，因为在使用泛型函数之前，这完全未知。有了约束，你可以使用 `CompareTo()` 函数将 `max` 与数组中的元素进行比较。`CompareTo()` 函数返回一个整数值：当调用它的对象（在此例中为 `max`）小于参数时，该值小于零；如果等于参数，则为零；如果大于参数，则大于零。

第二行指定泛型函数名称 `MaxElement`、其返回类型 `T` 及其参数列表。这看起来很像普通函数头，只不过它涉及泛型类型参数 `T`。泛型函数的返回类型以及参数类型规范中包含的数组元素类型均为类型 `T`，因此在使用泛型函数时会确定这两种类型。

## 使用泛型函数

调用泛型函数的最简单方法就是像使用普通函数一样使用它。例如，你可以像这样使用上一节中的泛型 `MaxElement()`：

```
array<double>^ data = {1.5, 3.5, 6.7, 4.2, 2.1};
double maxData = MaxElement(data);
```

编译器能够推断在此示例中传递给泛型函数的类型实参为 double，并相应地生成调用函数的代码。函数执行时，函数中的 T 实例会被替换为 double。如前所述，这不同于模板函数；编译时不会创建函数实例。编译后的泛型函数在调用时能够处理类型实参替换。

请注意，如果将字符串文本作为参数传递给泛型函数，编译器会推断类型实参为 String^，无论该字符串文本是窄字符串常量（如 "Hello!"）还是宽字符串常量（如 L"Hello!"）。

编译器可能无法从泛型函数调用中推断类型实参。在这种情况下，你可以在调用中函数名称后的尖括号之间显式指定类型实参。例如，你可以将前一段中的调用写为：

```
double maxData = MaxElement<double>(data);
```

指定显式类型实参后，不会出现歧义的可能性。

作为泛型函数的类型实参，可提供的类型存在限制。类型实参不能是原生 C++ 类类型，也不能是原生指针或引用，更不能是指向值类类型（如 int^）的句柄。因此，仅允许值类类型（如 int 或 double）和跟踪句柄（如 String^）（但不包括指向值类类型的句柄）。

让我们尝试一个可运行的示例。

## 尝试一下：使用泛型函数

以下示例定义并使用了三个泛型函数：

```
// Ex6_11.cpp : main project file.
// Defining and using generic functions
#include "stdafx.h"

using namespace System;

// Generic function to find the maximum element in an array
generic<typename T> where T:IComparable
T MaxElement(array<T>^ x)
{
    T max(x[0]);
    for(int i = 1; i < x->Length; i++)
        if(max->CompareTo(x[i]) < 0)
            max = x[i];
    return max;
}

// Generic function to remove an element from an array
generic<typename T> where T:IComparable
```

![](img/cd2ccde59e96c04ece6f9813fb59cffa_380_0.png)

```
array<T>^ RemoveElement(T element, array<T>^ data)
{
    array<T>^ newData = gcnew array<T>(data->Length - 1);
    int index(0); // Index to elements in newData array
    bool found(false); // Indicates that the element to remove was found
    for each(T item in data)
    {
        // Check for invalid index or element found
        if ((!found && item->CompareTo(element) == 0))
        {
            found = true;
            continue;
        }
        else
        {
            if(newData->Length == index)
            {
                Console::WriteLine(L"Element to remove not found");
                return data;
            }
            newData[index++] = item;
        }
    }
    return newData;
}
```

```
// Generic function to list an array
generic<typename T>
void ListElements(array<T>^ data)
{
    for each(T item in data)
    Console::Write(L"{0,10}", item);
    Console::WriteLine();
}
```

```
int main(array<System::String ^> ^args)
{
    array<double>^ data = {1.5, 3.5, 6.7, 4.2, 2.1};
    Console::WriteLine(L"Array contains:");
    ListElements(data);
    Console::WriteLine(L"\nMaximum element = {0}\n", MaxElement(data));
    array<double>^ result = RemoveElement(MaxElement(data), data);
    Console::WriteLine(L"After removing maximum, array contains:");
    ListElements(result);

    array<int>^ numbers = {3, 12, 7, 0, 10, 11};
    Console::WriteLine(L"\nArray contains:");
    ListElements(numbers);
    Console::WriteLine(L"\nMaximum element = {0}\n", MaxElement(numbers));
    Console::WriteLine(L"After removing maximum, array contains:");
    ListElements(RemoveElement(MaxElement(numbers), numbers));

    array<String^>^ strings = {L"Many", L"hands", L"make", L"light", L"work"};
    Console::WriteLine(L"\nArray contains:");
    ListElements(strings);
}
```

```
Console::WriteLine(L"\nMaximum element = {0}\n", MaxElement(strings));
Console::WriteLine(L"\nAfter removing maximum, array contains:");
ListElements(RemoveElement(MaxElement(strings), strings));
}
```

此示例的输出为：

```
Array contains:
1.5    3.5    6.7    4.2    2.1

Maximum element = 6.7

After removing maximum, array contains:
1.5    3.5    4.2    2.1

Array contains:
3    12    7    0    10    11

Maximum element = 12

After removing maximum, array contains:
3    7    0    10    11

Array contains:
Many    hands    make    light    work

Maximum element = work

After removing maximum, array contains:
Many    hands    make    light
```

## 工作原理

此示例定义的第一个泛型函数是 MaxElement()，它与你在前一节中看到的用于查找数组中最大元素的函数相同，因此我不会再次讨论它。

下一个泛型函数 RemoveElement() 会从第二个参数指定的数组中删除作为第一个参数传递的元素，并且该函数返回指向操作结果所得新数组的句柄。你可以从函数定义的前两行看到，参数类型和返回类型都涉及类型参数 T。

```
generic<typename T> where T:IComparable
array<T>^ RemoveElement(T element, array<T>^ data)
```

对 T 的约束与第一个泛型函数相同，这意味着无论用作类型实参的类型是什么，都必须实现 CompareTo() 函数，以允许比较该类型的对象。第二个参数和返回类型均为指向类型 T 元素数组的句柄。第一个参数只是类型 T。

