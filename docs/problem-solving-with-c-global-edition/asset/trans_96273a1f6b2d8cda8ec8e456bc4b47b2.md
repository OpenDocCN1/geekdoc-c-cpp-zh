

```
return second;
else
    return first;
}
```

- 2. 函数声明:

```
template<class T>
T absolute(T value);
//Precondition: The expressions x < 0 and -x are defined
//whenever x is of type T.
//Returns the absolute value of its argument.
```

### 定义:

```
template<class T>
T absolute(T value)
{
    if (value < 0)
        return -value;
    else
        return value;
}
```

- 3. 模板提供了一种机制，允许定义具有类型名参数的函数和类。

- 4. 任何类型，无论是原始类型（由 C++ 提供）还是用户定义的类型（类或结构体类型、枚举类型、定义的数组类型，或 int、float、double 等）。

- 5. 此处给出了函数声明和函数定义。它们与显示 7.10 中给出的版本基本相同，只是参数列表中的两个 int 更改为 BaseType。

### 函数声明:

```
template<class BaseType>
int search(const BaseType a[],
    int number_used, BaseType target);
//Precondition: number_used is <= the declared size of a.
//Also, a[0] through a[number_used-1] have values.
//Returns the first index such that a[index] == target,
//provided there is such an index; otherwise, returns -1.
```

### 定义:

```
template<class BaseType>
int search(const BaseType a[], int number_used,
    BaseType target)
{
   int index = 0, found = false;
   while ((!found) && (index < number_used))
     if (target == a[index])
       found = true;
     else
       index++;
   if (found)
     return index;
   else
     return -1;
}
```

- 6. 函数重载仅适用于提供了重载的类型。重载可能适用于自动转换为某些提供了重载的类型的类型，但可能不会按您预期的方式工作。模板解决方案适用于在调用时定义的任何类型，前提是满足 < 的定义要求。

```
7. //Uses iostream and cstdlib:
template<class T>
T Pair<T>::get_element(int position) const
{
   if (position == 1)
     return first;
   else if (position == 2)
     return second;
   else
   {
     cout << "Error: Illegal pair position.\n";
     exit(1);
   }
}
```

- 8. 没有默认初始化值的自然候选项，因此此构造函数不执行任何操作，但它确实允许您在不提供任何构造函数参数的情况下声明（未初始化）的对象。

```
template<class T>
Pair<T>::Pair()
{
   //Do nothing.
}
```

```
9. //Class for a pair of values, the first of type T1
//and the second of type T2:
template<class T1, class T2>
class HeterogeneousPair
{
public:
    HeterogeneousPair();
    HeterogeneousPair(T1 first_value, T2 second_value);
    void set_first(T1 value);
    void set_second(T2 value);
    T1 get_first() const;
    T2 get_second() const;
private:
    T1 first;
    T2 second;
};
```

成员函数定义如下:

```
template<class T1, class T2>
HeterogeneousPair<T1, T2>::HeterogeneousPair( )
//Do nothing.
{
}
```

```
template<class T1, class T2>
HeterogeneousPair<T1, T2>::HeterogeneousPair
(T1 first_value, T2 second_value)
: first(first_value), second(second_value)
{
    //Body intentionally empty.
}
```

```
template<class T1, class T2>
T1 HeterogeneousPair<T1, T2>::get_first() const
{
    return first;
}
```

```
template<class T1, class T2>
T2 HeterogeneousPair<T1, T2>::get_second() const
{
    return second;
}
```

```
template<class T1, class T2>
void HeterogeneousPair<T1, T2>::set_first(T1 value)
{
    first = value;
}
```

```
template<class T1, class T2>
void HeterogeneousPair<T1, T2>::set_second(T2 value)
{
    second = value;
}
```

- 10. 正确。

## 实践程序

实践程序通常可以通过直接应用本章介绍的编程原理的短程序来解决。

- 1. 为一个函数编写函数模板，该函数具有部分填充数组和数组基类型值的参数。如果该值在部分填充数组中，则函数返回包含该值的第一个索引变量的索引。如果该值不在数组中，则函数返回 -1。数组的基类型是一个类型参数。请注意，您需要两个参数来提供部分填充数组：一个用于数组，一个用于已使用的索引变量数量。另外，编写一个合适的测试程序来测试此函数模板。

- 2. 编写一个名为 `isgreater` 的模板函数。该函数接收两个相同类型的参数，如果第一个参数大于第二个参数，则返回 true。

- 3. 编写显示 14.6 中递归二分查找的模板版本。指定并讨论模板参数类型的要求。

## 编程项目

编程项目比实践程序需要更多的问题解决能力，并且通常可以以多种不同的方式解决。

- 1. 重写显示 17.4 和显示 17.6 中给出的类模板 `GenericList` 的定义，使其更通用。此更通用版本的附加功能是，您可以按顺序遍历列表中的项目。始终有一个项目是当前项目。您可以请求当前项目、将当前项目更改为下一项、将当前项目更改为上一项、通过将列表中的第一项设为当前项目来从列表开头开始，并请求列表中的第 n 项。为此，您将添加以下成员：一个记录当前项目在列表中的位置的额外成员变量、一个以值形式返回当前项目的成员函数、一个将下一项设为当前项目的成员函数、一个将上一项设为当前项目的成员函数、一个将列表中的第一项设为当前项目的成员函数，以及一个给定 n 作为参数并返回列表中第 n 项的成员函数。（按数组方式编号项目，因此第一项是第 0 项，下一项是第 1 项，以此类推。）

请注意，有些情况下这些函数操作是不可能的。例如，空列表没有第一项，任何列表中最后一项之后都没有项目。请务必测试空列表并适当处理。请务必测试列表的开头和结尾，并适当处理这些情况。编写一个合适的测试程序来测试此类模板。

- 2. 为一个函数编写模板，该函数有一个用于向量的参数，以及两个其他类型为整数的参数，用于指示向量中要交换其值的某些位置。如果给定的位置在向量上，则函数交换指定位置存储的值并返回交换后的向量。如果位置不在向量中，则函数打印相关错误消息。向量上的第一个位置是位置 0，下一个是 1，以此类推。向量上项目的类型应为基于模板的类型参数。

- 3. 重做第 7 章中的实践程序 3，但这次将函数 swapFrontBack 设为模板函数，并为数组的基类型设置类型参数。如果您先做了非模板版本，会有所帮助；换句话说，如果您还没有做过第 7 章中的实践程序 3，先做它会有所帮助。

- 4. 显示 17.3 给出了一个使用选择排序算法对数组进行排序的模板函数。编写一个类似的模板函数来对数组进行排序，但这次使用第 7 章显示 7.13 中描述的冒泡排序算法。那里的代码片段描述了对数组进行冒泡排序的非模板版本。您的任务是为冒泡排序算法编写相应的模板版本。编写一个测试程序，用不同类型数据的不同数组来测试您的函数。

- 5.（此项目要求您知道什么是栈以及如何使用动态数组。栈在第 14 章中介绍；动态数组在第 9 章中介绍。只有在您学习过第 9 章和第 14 章的情况下，这个项目才合适。）

编写一个栈类的模板版本。使用类型参数来表示存储在栈中的数据类型。使用动态数组来允许栈增长以容纳任意数量的项目。

- 6. 编写一个实现优先队列的类的模板版本。队列在第 13 章中讨论，优先队列在第 18 章中讨论。总而言之，优先队列本质上是一个项目列表

