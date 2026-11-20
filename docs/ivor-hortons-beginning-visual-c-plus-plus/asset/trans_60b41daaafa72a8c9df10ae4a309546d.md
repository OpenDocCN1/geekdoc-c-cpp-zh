

将引用一个包含5个整数的数组，其中元素的值分别为3、5、6、8和6。在循环中，item依次引用values数组中的每个元素。循环体中的第一条语句将当前元素值的两倍加1存储在item中。循环中的第二条语句输出新值，在宽度为五个字符的字段内右对齐；此代码片段产生的输出为：

```
7 11 13 17 13
```

很容易对这里发生的事情产生错误的认识。上面的for each循环不会更改values数组中的元素。item是一个变量，它依次访问每个数组元素的值；它不引用数组元素本身。

数组变量可以存储任何具有相同秩（秩即维度数量，对于data数组而言为1）和元素类型的数组的地址。例如：

```
data = gcnew array<int>(45);
```

此语句创建一个包含45个int类型元素的新一维数组，并将其地址存储在data中。句柄data原先引用的数组将被丢弃。

当然，数组中的元素可以是任何类型，因此你可以轻松创建一个字符串数组：

```
array<String^>^ names = { "Jack", "Jane", "Joe", "Jessica", "Jim", "Joanna" };
```

此数组的元素用大括号之间出现的字符串进行初始化，大括号之间的字符串数量决定了数组中的元素数量。String对象在CLR堆上创建，因此数组中的每个元素都是String^类型的跟踪句柄。

如果你在不初始化的情况下声明数组变量，然后希望它引用随后创建的数组，则必须显式创建数组才能使用初始值列表。示例如下：

```
array<String^>^ names;
names = gcnew array<String^>{ "Jack", "Jane", "Joe", "Jessica", "Jim", "Joanna" }; // Declare the array variable
```

第一条语句创建数组变量names，默认情况下将用nullptr初始化。第二条语句创建一个String^类型元素的数组，并用大括号之间字符串的句柄对其进行初始化。如果没有显式的gcnew定义，该语句将无法编译。

你可以使用Array类中定义的静态Clear()函数，将数组中任意序列的数值元素设置为零。使用类名调用静态函数。当你详细探索类时，将了解更多有关此类函数的信息。以下是如何使用Clear()函数清除double类型元素数组的示例：

```
Array::Clear(samples, 0, samples->Length); // Set all elements to zero
```

Clear()的第一个参数是要清除的数组，第二个参数是要清除的第一个元素的索引，第三个参数是要清除的元素数量。因此，此示例将samples数组的所有元素设置为0.0。如果将Clear()函数应用于String^等跟踪句柄数组，则元素将设置为nullptr；如果将其应用于bool元素数组，则元素将设置为false。

是时候在示例中使用CLR数组了。

## 试一试：使用CLR数组

在此示例中，你将生成一个包含随机值的数组，然后查找最大值。代码如下：

![](img/285328c3dc38864544b261ce1963585c_261_0.png)

// Ex4_13.cpp : main project file.
// Using a CLR array
#include "stdafx.h"

using namespace System;

int main(array<System::String ^> ^args)
{
    array<double>^ samples = gcnew array<double>(50);

    // Generate random element values
    Random^ generator = gcnew Random;
    for(int i = 0; i < samples->Length; i++)
        samples[i] = 100.0*generator->NextDouble();

    // Output the samples
    Console::WriteLine(L"The array contains the following values:");
    for(int i = 0; i < samples->Length; i++)
    {
        Console::Write(L"{0,10:F2}", samples[i]);
        if((i+1)%5 == 0)
            Console::WriteLine();
    }

    // Find the maximum value
    double max(0);
    for each(double sample in samples)
        if(max < sample)
            max = sample;

    Console::WriteLine(L"The maximum value in the array is {0:F2}", max);
    return 0;
}
```

此示例的典型输出如下：

```
The array contains the following values:
   30.38   73.93  29.82  93.00  78.14
   89.53   75.87   5.98  45.29  89.83
```

| 5.25 | 53.86 | 11.40 | 3.34 | 83.39 |
| :--- | :--- | :--- | :--- | :--- |
| 69.94 | 82.43 | 43.05 | 32.87 | 59.50 |
| 58.89 | 96.69 | 34.67 | 18.81 | 72.99 |
| 89.60 | 25.53 | 34.00 | 97.35 | 55.26 |
| 52.64 | 90.85 | 10.35 | 46.14 | 82.03 |
| 54.46 | 91.26 | 95.96 | 84.11 | 11.95 |
| 50.50 | 8.40 | 29.32 | 82.98 | 76.48 |
| 83.94 | 56.95 | 15.04 | 21.94 | 24.81 |

数组中的最大值为97.35

## 工作原理

你首先创建一个存储50个double类型值的数组：

```
array<double>^ samples = gcnew array<double>(50);
```

数组变量samples必须是跟踪句柄，因为CLR数组是在垃圾回收堆上创建的。

你使用以下语句用double类型的伪随机值填充数组：

```
Random^ generator = gcnew Random;
for(int i = 0 ; i < samples->Length ; i++)
   samples[i] = 100.0*generator->NextDouble();
```

第一条语句在CLR堆上创建一个Random类型的对象。Random对象具有生成伪随机值的函数。在此循环中，你使用NextDouble()函数，它返回介于0.0和1.0之间的double类型随机值。将其乘以100.0后，你得到介于0.0和100.0之间的值。for循环将随机值存储在samples数组的每个元素中。

Random对象还有一个Next()函数，它返回int类型的随机非负值。当你调用Next()函数并提供一个整数参数时，它将返回小于该参数值的随机非负整数。你还可以提供两个整数参数，分别表示要返回的随机整数的最小值和最大值。

下一个循环输出数组的内容，每行五个元素：

```
Console::WriteLine(L"The array contains the following values:");
for(int i = 0 ; i < samples->Length ; i++)
{
   Console::Write(L"{0,10:F2}", samples[i]);
   if((i+1)%5 == 0)
      Console::WriteLine();
}
```

在循环中，你以宽度为10且保留2位小数的方式写入每个元素的值。指定字段宽度可确保值按列对齐。当表达式(i+1)%5为零时（即每输出第五个元素值后），你还会向输出写入一个换行符，因此输出中每行显示五个值。

最后，你找出最大元素值是多少：

```
double max = 0;
for each(double sample in samples)
if(max < sample)
max = sample;
```

这里使用for each循环只是为了演示可以这样做。该循环将max与每个元素值逐一比较，每当元素大于max中的当前值时，max就被设置为该值。最终，max中保存的是最大元素值。

如果你还想记录最大元素的索引位置以及其值，这里可以使用for循环——例如：

```
double max = 0;
int index = 0;
for (int i = 0 ; i < samples->Length ; i++)
{
if(max < samples[i])
{
max = samples[i];
index = i;
}
}
```

## 对一维数组进行排序

System命名空间中的Array类定义了Sort()函数，用于将一维数组的元素按升序排序。要对数组进行排序，只需将数组句柄传递给Sort()函数即可。示例如下：

```
array<int>^ samples = { 27, 3, 54, 11, 18, 2, 16};
Array::Sort(samples); // Sort the array elements

for each(int value in samples)
Console::Write(L"{0} ", value); // Output the array elements
Console::WriteLine();
```

调用Sort()函数会将samples数组中元素的值重新排列为升序。执行此代码片段的结果是：

2 3 11 16 18 27 54

你还可以通过向Sort()函数提供两个额外参数来对数组中的一系列元素进行排序，分别指定要排序的第一个元素的索引和要排序的元素数量。例如：

```
array<int>^ samples = { 27, 3, 54, 11, 18, 2, 16};
Array::Sort(samples, 2, 3); // Sort elements 2 to 4
```

