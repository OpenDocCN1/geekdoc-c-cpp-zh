
当然，我们也必须调整辅助函数，使其适用于元素类型为 double 的数组。那么，让我们考虑一下在函数 sort 的函数体内被调用的辅助函数。这两个辅助函数是 swap_values 和 index_of_smallest。

我们已经看到，swap_values 可以应用于任何类型的变量，前提是我们将其定义为函数模板（如显示 17.1 所示）。让我们看看 index_of_smallest 是否以任何显著方式依赖于被排序数组的基类型。index_of_smallest 的定义如下重复，以便你可以研究其细节。

```cpp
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

函数 index_of_smallest 同样不以任何显著方式依赖于数组的基类型。如果我们将两个高亮显示的类型 int 替换为类型 double，那么我们就改变了函数 index_of_smallest，使其适用于基类型为 double 的数组。

要将函数 sort 改为可用于排序基类型为 double 的数组，我们只需将少数几个类型名 int 替换为类型名 double。此外，类型 double 并没有什么特别之处。我们可以对许多其他类型进行类似的替换。我们需要知道的关于该类型的唯一事情是，针对该类型定义了运算符 <。这是函数模板的完美场景。如果我们将少数几个类型名 int（在函数 sort 和 index_of_smallest 中）替换为一个类型参数，那么函数 sort 就可以排序任何类型的值数组，前提是该类型的值可以使用 < 运算符进行比较。在显示 17.2 中，我们编写了这样一个函数模板。

请注意，显示 17.2 中所示的函数模板 sort 可用于非数值的数组。在显示 17.3 的演示程序中，函数模板 sort 被调用来排序一个字符数组。字符可以使用 < 运算符进行比较。尽管 < 运算符应用于字符值时的确切含义可能因实现而异，但关于 < 如何对字母表中的字母进行排序，一些事情始终是成立的。当应用于两个大写字母时，运算符 < 测试第一个字母是否在字母顺序中位于第二个字母之前。同样，当应用于两个小写字母时，运算符 < 测试第一个字母是否在字母顺序中位于第二个字母之前。当混合使用大写和小写字母时，情况就不那么规范了，但显示 17.3 中的程序仅处理大写字母。在该程序中，一个

## 显示 17.2 一个泛型排序函数

```cpp
//This is file sortfunc.cpp

template<class T>
void swap_values(T& variable1, T& variable2)
    // The rest of the definition of swap_values is given in Display 17.1.

template<class BaseType>
int index_of_smallest(const BaseType a[], int start_index, int number_used)
{
    BaseType min = a[start_index];
    int index_of_min = start_index;

    for (int index = start_index + 1; index < number_used; index++)
        if (a[index] < min)
        {
            min = a[index];
            index_of_min = index;
            //min is the smallest of a[start_index] through a[index]
        }
    return index_of_min;
}

template<class BaseType>
void sort(BaseType a[], int number_used)
{
    int index_of_next_smallest;
    for (int index = 0; index < number_used - 1; index++)
    { // Place the correct value in a[index]:
        index_of_next_smallest =
            index_of_smallest(a, index, number_used);
        swap_values(a[index], a[index_of_next_smallest]);
        //a[0] <= a[1] <=...<= a[index] are the smallest of the original array
        //elements. The rest of the elements are in the remaining positions.
    }
}
```

字母数组

## 显示 17.3 使用泛型排序函数（第 1 部分，共 2 部分）

```cpp
1 //Demonstrates a generic sorting function.
2 #include <iostream>
3 using namespace std;
4
5 //The file sortfunc.cpp defines the following function:
6 //template<class BaseType>
7 //void sort(BaseType a[], int number_used);
8 //Precondition: number_used <= declared size of the array a.
9 //The array elements a[0] through a[number_used - 1] have values.
10 //Postcondition: The values of a[0] through a[number_used - 1] have
11 //been rearranged so that a[0] <= a[1] <= ... <= a[number_used - 1].
12
13 #include "sortfunc.cpp"
14
15 int main( )
16 {
17   int i;
18   int a[10] = {9, 8, 7, 6, 5, 1, 2, 3, 0, 4};
19   cout << "Unsorted integers:\n";
20   for (i = 0; i < 10; i++)
21     cout << a[i] << " ";
22   cout << endl;
23   sort(a, 10);
24   cout << "In sorted order the integers are:\n";
25   for (i = 0; i < 10; i++)
26     cout << a[i] << " ";
27   cout << endl;
28
29   double b[5] = {5.5, 4.4, 1.1, 3.3, 2.2};
30   cout << "Unsorted doubles:\n";
31   for (i = 0; i < 5; i++)
32     cout << b[i] << " ";
33   cout << endl;
34   sort(b, 5);
35   cout << "In sorted order the doubles are:\n";
36   for (i = 0; i < 5; i++)
37     cout << b[i] << " ";
38   cout << endl;
39
40   char c[7] = {'G', 'E', 'N', 'E', 'R', 'I', 'C'};
41   cout << "Unsorted characters:\n";
42   for (i = 0; i < 7; i++)
43     cout << c[i] << " ";
44   cout << endl;
```

许多编译器会允许此函数声明作为函数声明出现，而不仅仅是作为注释。但是，包含函数声明并非必需，因为函数的定义在文件 sortfunc.cpp 中，因此该定义实际上出现在 main 之前。

## 显示 17.3 使用泛型排序函数（第 2 部分，共 2 部分）

```cpp
sort(c, 7);
cout << "In sorted order the characters are:\n";
for (i = 0; i < 7; ++i)
    cout << c[i] << " ";
cout << endl;
return 0;
}
```

## 输出

未排序的整数：
9 8 7 6 5 1 2 3 0 4
排序后的整数为：
0 1 2 3 4 5 6 7 8 9
未排序的双精度浮点数：
5.5 4.4 1.1 3.3 2.2
排序后的双精度浮点数为：
1.1 2.2 3.3 4.4 5.5
未排序的字符：
G E N E R I C
排序后的字符为：
C E E G I N R

大写字母通过调用函数模板 sort 排序为字母顺序。（函数模板 sort 甚至可以对你定义的类的对象数组进行排序，前提是你重载了 < 运算符以应用于该类的对象。）

## 编程技巧 如何定义模板

当我们在显示 17.2 中定义函数模板时，我们从一个对类型为 int 的元素数组进行排序的函数开始。然后，我们通过将数组的基类型替换为类型参数 T 来创建模板。这是编写模板的一个良好通用策略。如果你想编写一个函数模板，首先编写一个根本不是模板、只是普通函数的版本。完全调试普通函数，然后通过将一些类型名替换为类型参数，将普通函数转换为模板。

这种方法有两个优点。首先，在定义普通函数时，你处理的是一个更具体的案例，这使得问题更容易可视化。其次，在每个阶段需要检查的细节更少：在担心算法本身时，你无需关心模板语法规则。

## 陷阱 将模板与不适当的类型一起使用

你可以将模板函数与任何类型一起使用，只要函数定义中的代码对该类型有意义。但是，模板函数中的所有代码都必须有意义，并且必须以适当的方式行为。例如，你不能将 swap_values 模板（显示 17.1）与类型参数替换为一种类型，该类型的赋值运算符根本无法工作或无法“正确”工作。

作为一个更具体的例子，假设你的程序定义了模板函数 swap_values，如显示 17.1 所示。你不能向程序中添加以下内容：

```cpp
int a[10], b[10];
// some code to fill arrays
swap_values(a, b);
```

这段代码无法工作，因为赋值不适用于数组类型。

## 自测练习

- 5. 显示 7.10 展示了一个名为 search 的函数，该函数在数组中搜索指定的整数。给出 search 的函数模板版本，该版本可用于搜索任何类型元素的数组。给出模板的函数声明和函数定义。（提示：它几乎与显示 7.10 中给出的函数相同。）

- 6. 在第 4 章的编程项目 11 中，你被要求重载 abs 函数，以便 abs 这个名字可以用于当时学过的几种内置类型。比较对 abs 函数的函数重载与在自测练习 2 中为此目的使用模板的异同。

2 本陷阱部分中的示例使用数组。如果你尚未学习数组（第 7 章），则应跳过本陷阱部分，并在学习数组后再返回。
