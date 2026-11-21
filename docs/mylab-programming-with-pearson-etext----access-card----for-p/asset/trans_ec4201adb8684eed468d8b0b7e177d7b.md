

## 辅助函数

当然，我们也必须调整辅助函数，使其适用于 double 类型元素的数组。那么让我们来考虑在 sort 函数体内部调用的辅助函数。这两个辅助函数是 swap_values 和 index_of_smallest。

我们已经看到 swap_values 可以应用于任何类型的变量，前提是我们将其定义为函数模板（如显示 17.1 所示）。让我们看看 index_of_smallest 是否以任何显著方式依赖于被排序数组的基类型。index_of_smallest 的定义如下重复，以便你可以研究其细节。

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

函数 index_of_smallest 同样不以任何显著方式依赖于数组的基类型。如果我们将两个高亮显示的 int 类型实例替换为 double 类型，那么我们就改变了 index_of_smallest 函数，使其适用于基类型为 double 的数组。

要将 sort 函数更改为可用于排序基类型为 double 的数组，我们只需将少数几个类型名 int 替换为类型名 double。此外，double 类型并没有什么特别之处。我们可以对许多其他类型进行类似的替换。我们需要知道的关于该类型的唯一事情是，运算符 < 对该类型已定义。这是函数模板的完美场景。如果我们将 sort 和 index_of_smallest 函数中少数几个类型名 int 替换为类型参数，那么 sort 函数可以排序任何类型的值的数组，前提是该类型的值可以使用 < 运算符进行比较。在显示 17.2 中，我们编写了这样一个函数模板。

请注意，显示 17.2 中所示的函数模板 sort 可以用于非数值的数组。在显示 17.3 的演示程序中，函数模板 sort 被调用来排序一个字符数组。字符可以使用 < 运算符进行比较。虽然 < 运算符应用于字符值的确切含义可能因实现而异，但关于 < 如何对字母表中的字母进行排序，有些事情总是成立的。当应用于两个大写字母时，运算符 < 测试第一个字母是否在字母顺序中位于第二个字母之前。同样，当应用于两个小写字母时，运算符 < 测试第一个字母是否在字母顺序中位于第二个字母之前。当你混合大写和小写字母时，情况就不那么规范了，但显示 17.3 中所示的程序仅处理大写字母。在该程序中，一个字符数组

## 显示 17.2 一个通用排序函数

```
//This is file sortfunc.cpp
template<class T>
void swap_values(T& variable1, T& variable2)
    //The rest of the definition of swap_values is given in Display 17.1.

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
        }//min is the smallest of a[start_index] through a[index]

    return index_of_min;
}

template<class BaseType>
void sort(BaseType a[], int number_used)
{
    int index_of_next_smallest;
    for (int index = 0; index < number_used - 1; index++)
        {//Place the correct value in a[index]:
            index_of_next_smallest =
                index_of_smallest(a, index, number_used);
            swap_values(a[index], a[index_of_next_smallest]);
            //a[0] < a[1] <=...< a[index] are the smallest of the original array
            //elements. The rest of the elements are in the remaining positions.
        }
}
```

许多编译器会允许此函数声明作为函数声明出现，而不仅仅是作为注释。但是，包含函数声明并非必需，因为函数的定义在文件 sortfunc.cpp 中，因此定义实际上出现在 main 之前

## 显示 17.3 使用通用排序函数（第 1 部分，共 2 部分）

//Demonstrates a generic sorting function.
#include <iostream>
using namespace std;

//The file sortfunc.cpp defines the following function:
//template<class BaseType>
void sort(BaseType a[], int number_used);
//Precondition: number_used <= declared size of the array.
//The array elements a[0] through a[number_used - 1] have values.
//Postcondition: The values of a[0] through a[number_used - 1] have
//been rearranged so that a[0] <= a[1] <= ... <= a[number_used - 1].

#include "sortfunc.cpp"

int main( )
{
   int i;

   int a[10] = {9, 8, 7, 6, 5, 1, 2, 3, 0, 4};
   cout << "Unsorted integers:\n";
   for (i = 0; i < 10; i++)
      cout << a[i] << "  ";
   cout << endl;

   sort(a, 10);
   cout << "In sorted order the integers are:\n";
   for (i = 0; i < 10; i++)
      cout << a[i] << "  ";
   cout << endl;

   double b[5] = {5.5, 4.4, 1.1, 3.3, 2.2};
   cout << "Unsorted doubles:\n";
   for (i = 0; i < 5; i++)
      cout << b[i] << "  ";
   cout << endl;

   sort(b, 5);
   cout << "In sorted order the doubles are:\n";
   for (i = 0; i < 5; i++)
      cout << b[i] << "  ";
   cout << endl;

   char c[7] = {'G', 'E', 'N', 'E', 'R', 'I', 'C'};
   cout << "Unsorted characters:\n";
   for (i = 0; i < 7; i++)
      cout << c[i] << "  ";
   cout << endl;
}

## 显示 17.3 使用通用排序函数（第 2 部分，共 2 部分）

```
sort(c, 7);
cout << "In sorted order the characters are:\n";
for (i = 0; i < 7; i++)
    cout << c[i] << " ";
cout << endl;
return 0;
}
```

## 输出

```
Unsorted integers:
9 8 7 6 5 1 2 3 0 4
In sorted order the integers are:
0 1 2 3 4 5 6 7 8 9
Unsorted doubles:
5.5 4.4 1.1 3.3 2.2
In sorted order the doubles are:
1.1 2.2 3.3 4.4 5.5
Unsorted characters:
GENERIC
In sorted order the characters are:
C E E G I N R
```

大写字母通过调用函数模板 sort 排序为字母顺序。（函数模板 sort 甚至会对你定义的类的对象数组进行排序，前提是你重载了 < 运算符以应用于该类的对象。）

## 编程技巧 如何定义模板

当我们在显示 17.2 中定义函数模板时，我们从一个排序 int 类型元素数组的函数开始。然后我们通过将数组的基类型替换为类型参数 T 来创建模板。这是编写模板的一个良好一般策略。如果你想编写一个函数模板，首先编写一个根本不是模板、只是普通函数的版本。完全调试普通函数，然后通过将一些类型名替换为类型参数将普通函数转换为模板。这种方法有两个优点。首先，在定义普通函数时，你处理的是一个更具体的案例，这使得问题更容易可视化。其次，在每个阶段你需要检查的细节更少：在担心算法本身时，你无需担心模板语法规则。

## 陷阱 将模板与不适当的类型一起使用

你可以将模板函数与任何类型一起使用，只要函数定义中的代码对该类型有意义。但是，模板函数中的所有代码都必须有意义，并且必须以适当的方式行为。例如，你不能将 swap_values 模板（显示 17.1）与类型参数替换为根本不支持赋值运算符或不“正确”支持赋值运算符的类型一起使用。

作为一个更具体的例子，假设你的程序定义了如显示 17.1 所示的模板函数 swap_values。你不能向程序中添加以下内容：

```
int a[10], b[10];
<some code to fill arrays>
swap_values(a, b);
```

此代码无法工作，因为赋值不适用于数组类型。

## 自我测试练习

- 5. 显示 7.10 展示了一个名为 search 的函数，它在数组中搜索指定的整数。给出一个 search 的函数模板版本，可用于搜索任何类型元素的数组。给出模板的函数声明和函数定义。（提示：它几乎与显示 7.10 中给出的函数相同）。

- 6. 在第 4 章的实践程序 8 中，你被要求重载 abs 函数，使 abs 名称可用于当时学过的几种内置类型。比较对 abs 函数的函数重载与在自我测试练习 2 中为此目的使用模板的异同。

