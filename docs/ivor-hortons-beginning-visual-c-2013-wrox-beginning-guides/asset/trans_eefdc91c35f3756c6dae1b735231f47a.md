

```cpp
cout << endl << "Enter gas quantity: ";
cin >> gas[count]; // Read gas quantity
cout << "Enter odometer reading: ";
cin >> miles[count]; // Read odometer value

++count;
cout << "Do you want to enter another(y or n)? ";
cin >> indicator;
}
if(count <= 1) // count = 1 after 1 entry completed
{ // ... we need at least 2
cout << endl << "Sorry - at least two readings are necessary.";
return 0;
}

// Output results from 2nd entry to last entry
for(int i = 1; i < count; i++)
{
cout << endl
<< setw(2) << i << ". " // Output sequence number
<< "Gas purchased = " << gas[i] << " gallons" // Output gas
<< " resulted in "
<< (miles[i] - miles[i - 1])/gas[i] << " miles per gallon.";
}
cout << endl;
return 0;
}
```

该程序假设您每次都加满油箱，因此购买的汽油量即为行驶所记录距离所消耗的燃油量。以下是输出示例：

```
Enter gas quantity: 12.8
Enter odometer reading: 25832
Do you want to enter another(y or n)? y
Enter gas quantity: 14.9
Enter odometer reading: 26337
Do you want to enter another(y or n)? y
Enter gas quantity: 11.8
Enter odometer reading: 26598
Do you want to enter another(y or n)? n

1.Gas purchased = 14.9 gallons resulted in 33.8926 miles per gallon.
2.Gas purchased = 11.8 gallons resulted in 22.1186 miles per gallon.
```

## 工作原理

由于您需要计算两个里程表读数之差，以得出所用汽油行驶的英里数，因此只使用第一组输入值中的里程表读数——第一次购买的汽油被忽略，因为它之前就已被使用。输出中的第二段期间，交通想必非常拥堵——或者可能是驻车制动器未松开。

存储输入数据的数组 gas 和 miles 的维度由常量 MAX 的值决定。通过更改 MAX 的值，您可以修改程序以容纳不同数量的最大输入值。这种技术使程序在可处理的信息量方面具有灵活性。当然，所有程序代码都必须考虑到数组维度，或由 `const` 变量指定的任何其他参数。在实践中，这几乎不构成困难，因此没有理由不采用这种方法。您将在后面看到如何在程序执行时分配内存，从而无需预先固定数据存储的内存。

## 输入数据

数据值在 `while` 循环中读取。由于循环变量 `count` 可以从 0 运行到 `MAX - 1`，用户无法输入超过数组可处理的数量。您分别将 `count` 和 `indicator` 初始化为 0 和 `'y'`，因此 `while` 循环至少会进入一次。每个输入值都有提示，该值被读入相应的数组元素。用于存储特定值的元素由 `count` 决定，对于第一个输入，`count` 为 0。数组元素在 `cin` 语句中通过使用 `count` 作为索引来指定，然后 `count` 递增，准备好读取下一个值。

输入每个值后，程序会提示确认是否要输入另一个值。输入的字符被读入 `indicator` 并在循环条件中进行测试。除非输入 `'y'` 或 `'Y'` 且 `count` 小于指定的最大值 `MAX`，否则循环将终止。

输入循环结束后（无论以何种方式结束），`count` 包含比每个数组中最后输入元素的索引大 1 的值。（请记住，我们在输入每个值后都会递增它。）这会被检查，以验证是否至少输入了两组值。如果不是这种情况，程序会显示一条合适的消息后结束，因为计算里程数需要两个里程表读数。

## 生成结果

输出在 `for` 循环中生成。控制变量 `i` 从 1 运行到 `count-1`，允许将里程数计算为当前元素 `miles[i]` 与前一个元素 `miles[i - 1]` 之差。索引值可以是任何计算结果为整数的表达式，该整数代表相关数组的合法索引，即从 0 到数组元素个数减 1 的值。

如果索引值超出数组元素范围，您将引用一个可能包含其他数据、垃圾值甚至程序代码的伪位置。如果对该元素的引用出现在表达式中，您将在计算中使用某个任意值，这肯定会产生您意想不到的结果。如果您使用非法索引在数组元素中存储结果，将会覆盖该位置中原本存在的任何内容。当这是您程序代码的一部分时，后果将是灾难性的。如果您使用非法索引值，编译器或运行时都不会产生任何警告。防止这种情况的唯一方法是编写程序代码来避免其发生。

![](img/a15a882028969bf2beb78a417e3d0eec_172_0.png)

## 初始化数组

要在定义数组时对其进行初始化，请将初始化值放在初始化列表中。以下是示例：

```
int engine_size[5] { 200, 250, 300, 350, 400 };
```

该数组名为 engine_size，包含五个元素，每个元素存储 int 类型的值。初始化列表中的值对应连续的索引值，因此在这种情况下，engine_size[0] 的值为 200，engine_size[1] 的值为 250，engine_size[2] 的值为 300，以此类推。

您不能指定的初始化值多于数组中的元素数量，但可以包含更少。如果更少，则值将分配给连续的元素，从第一个元素开始——即对应索引 0 的元素。您未提供值的数组元素将初始化为零。这与不提供初始化列表不同。没有初始化列表时，数组元素包含垃圾值。您可以使用空初始化列表将所有数组元素初始化为零。例如：

```
long data[100] {}; // Initialize all elements to zero
```

您也可以省略数组的维度，前提是提供初始化值。数组元素的数量将等于初始化值的数量。例如：

```
int value[] { 2, 3, 4 };
```

这定义了一个包含三个元素的数组，其初始值分别为 2、3 和 4。

> 注意 初始化数组的旧语法是在初始化列表前加上 =，例如：
> int value[] = { 2, 3, 4 };
> 该语法仍然有效，因此您不时会遇到它。

## 试一试 初始化数组

此示例演示未初始化的数组中会包含垃圾值：

```
// Ex4_02.cpp
// Demonstrating array initialization
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;
int main()
{
   int value[5] { 1, 2, 3, 4 };
   cout << endl;
   for(int i {}; i < 5; i++)
   cout << setw(12) << value[i];

   cout << endl;
   for(int i {}; i < 5; i++)
   cout << setw(12) << junk[i];

   cout << endl;
   return 0;
}
```

您定义了两个数组，value 和 junk。您部分初始化了 value，而完全没有初始化 junk。程序生成两行输出，在我的计算机上如下所示：

```
1 2 3 0 0
-858993460 -858993460 -858993460 -858993460 -858993460
```

第二行（对应 junk[0] 到 junk[4] 的值）在您的 PC 上可能不同。

## 工作原理

value 数组的前三个值是初始化值，最后两个具有默认值 0。对于 junk，所有值在您的程序上下文中都是无意义的，因为您未提供任何初始值。

> 注意 在调试模式下，未初始化变量中的字节将被设置为 0xcc，因此值不会是任意的。您可以在前面的输出中看到，未初始化变量的值全部相同，因为这是在调试模式下编译的。

## 使用基于范围的 for 循环

您已经看到可以使用 for 循环遍历数组中的所有元素。基于范围的 for 循环使这变得更加容易。通过示例，该循环易于理解：

```
double temperatures[] {65.5, 68.0, 75.0, 77.5, 76.4, 73.8, 80.1};
int count {};
for(double t : temperatures)
{
sum += t;
++count;
}
double average = sum/count;
```

这计算了 temperatures 数组中值的平均值。for 后面的括号包含由冒号分隔的两个内容：第一个指定将访问第二个所指定集合中每个值的变量。变量 t 将在执行循环体之前依次被赋予 temperatures 数组中每个元素的值。这累加了数组元素的总和。循环还在 count 中累加元素总数，以便在循环后计算平均值。

