
## 陷阱：编译器的复杂性

然而，大多数函数模板只需要一个类型参数。你不能有未使用的模板参数；也就是说，每个模板参数都必须在你的模板函数中使用。

许多编译器不允许模板的分离编译，因此你可能需要将模板定义与使用它的代码包含在一起。和往常一样，至少函数声明必须出现在任何使用模板函数之前。

最安全的策略是不使用模板函数声明，并确保函数模板定义出现在使用它的同一文件中，并且出现在函数模板被调用之前。但是，函数模板定义可以通过 #include 指令出现。你可以在一个文件中给出函数模板定义，然后在使用模板函数的文件中 #include 该文件。

另一种常见的技术是将定义和实现都放在头文件中。如果你使用这种技术，那么你将只有一个头文件（.h）而没有实现文件（.cpp）。最后，另一种替代方法是包含模板类的实现文件（.cpp）而不是头文件（.h）。

某些 C++ 编译器对使用模板有额外的特殊要求。如果你在编译模板时遇到困难，请查阅手册或咨询当地专家。你可能需要设置特殊选项，或重新安排文件中模板定义和其他项目的顺序。

## 函数模板

函数模板的函数定义和函数声明均以以下内容开头：

```
template<class Type_Parameter>
```

函数声明（如果使用）和定义与任何普通函数声明和定义相同，只是 Type_Parameter 可以用来代替类型。

例如，以下是函数模板的函数声明：

```
template<class T>
void show_stuff(int stuff1, T stuff2, T stuff3);
```

此函数模板的定义可能如下：

```
template<class T>
void show_stuff(int stuff1, T stuff2, T stuff3)
{
    cout << stuff1 << endl
        << stuff2 << endl
        << stuff3 << endl;
}
```

本示例中给出的函数模板相当于为每个可能的类型名各拥有一个函数声明和一个函数定义。类型名会替换类型参数（在上述示例中为 T）。例如，考虑以下函数调用：
`show_stuff(2, 3.3, 4.4);`

执行此函数调用时，编译器使用将 T 替换为类型名 double 后得到的函数定义。对于你使用模板的每种不同类型，都会生成一个单独的定义，但对于未使用的类型则不会。无论你使用模板多少次，对于特定类型只会生成一个定义。

## 自测练习

- 1. 编写一个名为 maximum 的函数模板。该函数以两个相同类型的值作为参数，并返回两个参数中较大的一个（如果相等，则返回任意一个值）。为该模板提供函数声明和函数定义。你将在定义中使用运算符 <。因此，此函数模板仅适用于定义了 < 的类型。为函数声明编写一个解释此限制的注释。

- 2. 我们使用过三种绝对值函数：abs、labs 和 fabs。这些函数仅在参数类型上有所不同。为绝对值函数提供一个函数模板可能更好。为一个名为 absolute 的绝对值函数提供函数模板。该模板仅适用于定义了 <、定义了一元取反运算符，并且可以将常量 0 与该类型的值进行比较的类型。因此，函数 absolute 可以与任何数值类型（如 int、long 和 double）一起调用。为该模板提供函数声明和函数定义。

- 3. 定义或描述 C++ 的模板机制。

- 4. 在模板前缀 `template<class T>` 中，参数 T 是什么类型的变量？
  - a. T 必须是类。
  - b. T 不能是类。
  - c. T 只能是 C++ 语言内置的类型。
  - d. T 可以是任何类型，无论是 C++ 内置的还是程序员定义的。

## 算法抽象

正如我们在讨论 swap_values 函数时所见，交换两个变量值有一个非常通用的算法，这个更通用的算法适用于任何类型的变量。使用函数模板，我们能够在 C++ 中表达这个更通用的算法。这是算法抽象的一个非常简单的例子。当我们说我们使用算法抽象时，意思是我们以非常通用的方式表达算法，以便忽略偶然的细节并专注于算法的实质部分。函数模板是支持算法抽象的 C++ 特性之一。

## 编程示例 一个通用排序函数

在第 7 章中，我们给出了一个简单的排序算法，用于对 int 类型值的数组进行排序。该算法在 C++ 代码中实现为函数 sort，我们在显示 7.12 中给出了它。这里我们重复此函数 sort 的定义：

```
void sort(int a[], int number_used)
{
    int index_of_next_smallest;
    for (int index = 0; index < number_used - 1; index++)
    {//Place the correct value in a[index]:
        index_of_next_smallest =
            index_of_smallest(a, index, number_used);
        swap_values(a[index], a[index_of_next_smallest]);
        //a[0] <= a[1] <=...<= a[index] are the smallest of
        //the original array elements. The rest of the
        //elements are in the remaining positions.
    }
}
```

如果你研究此函数 sort 的定义，你会发现数组的基类型从未以任何重要方式被使用。如果我们将函数头中数组的基类型替换为类型 double，那么我们将得到一个适用于 double 类型值数组的排序函数。

### 辅助函数

当然，我们也必须调整辅助函数，使它们适用于 double 类型元素的数组。因此，让我们考虑在函数 sort 函数体内部调用的辅助函数。这两个辅助函数是 swap_values 和 index_of_smallest。

我们已经看到，swap_values 可以应用于任何类型的变量，前提是我们将其定义为函数模板（如显示 17.1 所示）。让我们看看 index_of_smallest 是否以任何重要方式依赖于正在排序的数组的基类型。index_of_smallest 的定义如下重复，以便你可以研究其细节。

```
int index_of_smallest(const int a[], int start_index,
   int number_used)
{
   int min = a[start_index];
   int index_of_min = start_index;
   for (int index = start_index + 1;
        index < number_used; index++)
   {
      if (a[index] < min)
      {
         min = a[index];
         index_of_min = index;
         //min is the smallest of a[start_index] through
         //a[index]
      }
   }
   return index_of_min;
}
```

函数 index_of_smallest 也并不以任何重要方式依赖于数组的基类型。如果我们将类型 int 的两个高亮实例替换为类型 double，那么我们就已将函数 index_of_smallest 更改为适用于基类型为 double 的数组。

要更改函数 sort 使其可用于对基类型为 double 的数组进行排序，我们只需将类型名 int 的几个实例替换为类型名 double。此外，类型 double 没有任何特殊之处。我们可以对许多其他类型进行类似的替换。我们需要知道的关于类型的唯一事情是，该类型定义了运算符 <。这是函数模板的完美场景。如果我们将函数 sort 和 index_of_smallest 中类型名 int 的几个实例替换为类型参数，那么函数 sort 可以对任何类型的值数组进行排序，前提是该类型的值可以使用 < 运算符进行比较。在显示 17.2 中，我们编写了这样一个函数模板。

请注意，显示 17.2 中所示的函数模板 sort 可以与非数值的数组一起使用。在显示 17.3 的示范程序中，函数模板 sort 被调用以对字符数组进行排序。字符可以使用 < 运算符进行比较。尽管应用于字符值的 < 运算符的确切含义可能因一个
