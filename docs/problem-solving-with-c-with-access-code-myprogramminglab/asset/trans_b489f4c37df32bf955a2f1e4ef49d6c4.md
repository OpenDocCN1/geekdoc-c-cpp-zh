

从这个角度看，数组有三个部分：第一个索引变量的地址（内存中的位置）、数组的基类型（决定每个索引变量使用多少内存）以及数组的大小（即索引变量的数量）。当数组作为数组参数传递给函数时，这三个部分中只有第一部分会传递给函数。当数组参数被代入其对应的形式参数时，传入的只是数组第一个索引变量的地址。数组参数的基类型必须与形式参数的基类型匹配，因此函数也知道数组的基类型。然而，数组参数不会告诉函数数组的大小。当函数体中的代码执行时，计算机知道数组在内存中的起始位置以及每个索引变量使用多少内存，但（除非你做特殊处理）它不知道数组有多少个索引变量。这就是为什么你始终需要另一个int参数来告诉函数数组的大小至关重要。这也是为什么任何数组参数都不等同于按引用传递参数的原因。你可以将数组参数视为一种弱形式的按引用传递参数，其中数组的所有信息都告诉函数，除了数组的大小。

这些数组参数可能看起来有点奇怪，但由于其看似奇怪的定义，它们至少有一个非常好的特性。这种优点最好通过再次查看显示7.4中给出的函数fill_up的示例来说明。只要数组的基类型是int，同一个函数就可以用于填充任何大小的数组。例如，假设你有以下数组声明：

```
int score[5], time[10];
```

下面对fill_up的第一次调用用五个值填充数组score，第二次调用用十个值填充数组time：

```
fill_up(score, 5);
fill_up(time, 10);
```

你可以对不同大小的数组参数使用同一个函数，因为大小是一个单独的参数。

## const参数修饰符

当你在函数调用中使用数组参数时，函数可以更改数组中存储的值。这通常没问题。然而，在复杂的函数定义中，你可能会编写无意中更改数组中一个或多个值的代码，即使该数组根本不应该被更改。作为预防措施，你可以告诉编译器你不打算

2 如果你听说过指针，这听起来就像指针，确实，数组参数是通过传递指向其第一个（第0个）索引变量的指针来传递的。我们将在第9章讨论这一点。如果你还没有学习过指针，可以安全地忽略此脚注。

更改数组参数，计算机会检查以确保你的代码不会无意中更改数组中的任何值。要告诉编译器数组参数不应由你的函数更改，你在该参数位置的数组参数前插入修饰符const。使用const修饰的数组参数称为常量数组参数。

例如，以下函数输出数组中的值但不更改数组中的值：

```
void show_the_world(int a[], int size_of_a)
//Precondition: size_of_a is the declared size of the array a.
//All indexed variables of a have been given values.
//Postcondition: The values in a have been written
//to the screen.
{
    cout << "The array contains the following values:\n";
    for (int i = 0; i < size_of_a; i++)
        cout << a[i] << " ";
    cout << endl;
}
```

该函数工作正常。然而，作为额外的安全措施，你可以按如下方式在函数标题中添加修饰符const：

```
void show_the_world(const int a[], int size_of_a)
```

添加此修饰符const后，如果函数定义中包含更改数组参数中任何值的错误，计算机将发出错误消息。

## 数组形式参数和实参

例如，以下是函数show_the_world的一个版本，其中包含一个无意中更改数组参数值的错误。幸运的是，此函数定义版本包含修饰符const，因此错误消息会告诉我们数组已被更改。此错误消息将有助于解释错误：

```
void show_the_world(const int a[], int size_of_a)
//Precondition: size_of_a is the declared size of the array a.
//All indexed variables of a have been given values.
//Postcondition: The values in a have been written
//to the screen.
{
    cout << "The array contains the following values:\n";
    for (int i = 0; i < size_of_a; a[i++])
        cout << a[i] << " ";
    cout << endl;
}
```

如果我们在此函数定义中没有使用const修饰符并且犯了所示的错误，该函数将在没有任何错误消息的情况下编译和运行。然而，代码将包含一个无限循环，不断递增a[0]并将其新值写入屏幕。

show_the_world的此错误版本的问题是for循环中递增了错误的项目。索引变量a[i]被递增，但应该是索引i被递增。在此错误版本中，索引i从值0开始，该值从未更改。但是a[i]（与a[0]相同）被递增。当索引变量a[i]被递增时，这会更改数组中的一个值，由于我们包含了修饰符const，计算机将发出警告消息。该错误消息应作为出错的线索。

你通常在程序中除了函数定义外还有函数声明。当你在函数定义中使用const修饰符时，还必须在函数声明中使用它，以便函数标题和函数声明保持一致。

修饰符const可以用于任何类型的参数，但通常仅用于数组参数和类的按引用传递参数，这些内容将在第11章讨论。

## 陷阱：const参数使用不一致

const参数修饰符是一揽子交易。如果你对特定类型的一个数组参数使用它，那么你应该对每个具有该类型且不被函数更改的其他数组参数也使用它。原因与函数调用中的函数调用有关。请考虑函数show_difference的定义，如下所示，并附带定义中使用的函数的声明：

```
//double compute_average(int a [], int number_used);
//Returns the average of the elements in the first number_used
//elements of the array a. The array a is unchanged.

void show_difference(const int a [], int number_used)
{
   double average = compute_average(a, number_used);
   cout << "Average of the " << number_used
        << " numbers = " << average << endl
        << "The numbers are:\n";
   for (int index = 0; index < number_used; index++)
      cout << a[index] << " differs from average by "
           << (a[index] - average) << endl;
}
```

此代码在大多数编译器中会生成错误消息或警告消息。函数compute_average不会更改其参数a。然而，当编译器处理show_difference的函数定义时，它会认为compute_average会（或至少可能）更改其参数a的值。这是因为，在翻译show_difference的函数定义时，编译器关于compute_average所知道的全部是compute_average的函数声明，而该函数声明不包含const来告诉编译器参数a不会被更改。因此，如果你在函数show_difference中对参数a使用const，那么你也应该在函数compute_average中对参数a使用修饰符const。compute_average的函数声明应如下所示：

```
double compute_average(const int a [], int number_used);
```

## 返回数组的函数

函数可能无法以返回int或double类型值的同样方式返回数组。有一种方法可以获得或多或少

