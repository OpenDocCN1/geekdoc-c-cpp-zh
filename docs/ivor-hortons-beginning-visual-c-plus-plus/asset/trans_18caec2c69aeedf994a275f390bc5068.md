

```cpp
using std::setw;

int main()
{
   const int MAX(20);      // Maximum number of values
   double gas[ MAX ];      // Gas quantity in gallons
   long miles[ MAX ];      // Odometer readings
   int count(0);           // Loop counter
   char indicator( 'y' );  // Input indicator

   while( ( 'y' == indicator || 'Y' == indicator) && count < MAX )
   {
      cout << endl << "Enter gas quantity: ";
      cin >> gas[count];                       // Read gas quantity
      cout << "Enter odometer reading: ";      // Read odometer value
      cin >> miles[count];

      ++count;
      cout << "Do you want to enter another(y or n)? ";
      cin >> indicator;
   }

   if(count <= 1)                              // count = 1 after 1 entry completed
   {                                           // ... we need at least 2
      cout << endl << "Sorry - at least two readings are necessary.";
      return 0;
   }

   // Output results from 2nd entry to last entry
   for(int i = 1; i < count; i++)
   {
      cout << endl
           << setw(2) << i << ".Gas purchased = " << gas[i] << " gallons"
           << " resulted in "                    // Output miles per gallon
           << (miles[i] - miles[i - 1])/gas[i] << " miles per gallon.";
   }
   cout << endl;
   return 0;
}
```

本程序假设您每次都加满油箱，因此购买的汽油量即为行驶所记录距离所消耗的燃油量。以下是本示例生成的输出：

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

由于我们需要计算两个里程表读数之差，以得出所用汽油行驶的英里数，因此只使用第一组输入值中的里程表读数——第一次购买的汽油被忽略，因为它是在之前行驶的英里数中消耗掉的。

输出中显示的第二段期间，交通想必非常糟糕——或者可能是驻车制动忘记松开了。

用于存储输入数据的两个数组 gas 和 miles 的维度由名为 MAX 的常量的值确定。通过更改 MAX 的值，您可以修改程序以容纳不同数量的最大输入值。这种技术通常用于使程序在可处理的信息量方面具有灵活性。当然，所有程序代码都必须编写以考虑数组维度，或由 const 变量指定的任何其他参数。然而，在实践中这几乎没有困难，因此您没有理由不采用这种方法。您还将在后面看到如何在程序执行时为存储数据分配内存，因此您不需要预先固定分配给数据存储的内存量。

## 输入数据

数据值在 while 循环中读取。由于循环变量 count 可以从 0 运行到 MAX - 1，我们允许程序用户输入的值比数组能处理的更多。您分别将变量 count 和 indicator 初始化为 0 和 'y'，以便 while 循环至少进入一次。每个所需的输入值都有一个提示，该值被读入相应的数组元素。用于存储特定值的元素由变量 count 决定，对于第一个输入，count 为 0。数组元素在 cin 语句中通过使用 count 作为索引来指定，然后 count 递增，准备好读取下一个值。

输入每个值后，程序会提示确认是否要输入另一个值。输入的字符被读入变量 indicator，然后在循环条件中进行测试。除非输入了 'y' 或 'Y' 且变量 count 小于指定的最大值 MAX，否则循环将终止。

输入循环结束后（无论以何种方式结束），count 的值包含比每个数组中最后输入元素的索引值多 1。（请记住，在输入每个新元素后都要递增它。）这是为了验证是否至少输入了两对值。如果不是这种情况，程序会显示一条合适的消息后结束，因为计算里程数需要两个里程表读数。

## 生成结果

输出在 for 循环中生成。控制变量 i 从 1 运行到 count-1，允许将里程数计算为当前元素 miles[i] 与前一个元素 miles[i - 1] 之间的差值。请注意，索引值可以是任何计算结果为整数的表达式，该整数代表相关数组的合法索引，即从 0 到数组元素个数减 1 的索引值。

如果索引表达式的值超出了合法数组元素对应的范围，您将引用一个可能包含其他数据、垃圾数据甚至程序代码的无效数据位置。如果对该元素的引用出现在表达式中，您将在计算中使用某个任意数据值，这肯定会产生您意想不到的结果。如果您使用非法索引值在数组元素中存储结果，您将覆盖该位置中原本存在的任何内容。当这成为您程序代码的一部分时，后果将是灾难性的。如果您使用非法索引值，编译器或运行时都不会产生任何警告。防止这种情况的唯一方法是编写程序来避免其发生。

对于除第一个以外的所有输入值，输出由单个 cout 语句生成。每行输出还使用循环控制变量 i 生成行号。每加仑英里数直接在输出语句中计算。您可以在表达式中像使用任何其他变量一样使用数组元素。

## 初始化数组

在声明中初始化数组时，您将用逗号分隔的初始化值放在花括号之间，并在数组名称后的等号之后放置一组初始值。以下是声明和初始化数组的示例：

```
int cubic_inches[5] = { 200, 250, 300, 350, 400 };
```

该数组名为 cubic_inches，包含五个元素，每个元素存储 int 类型的值。花括号之间的初始化列表中的值对应于数组的连续索引值，因此在此示例中，cubic_inches[0] 的值为 200，cubic_inches[1] 的值为 250，cubic_inches[2] 的值为 300，依此类推。

您不能指定的初始化值多于数组中的元素数量，但可以包含更少。如果更少，则值从第一个元素（即对应索引值 0 的元素）开始分配给连续元素。您未提供初始值的数组元素将初始化为零。这与不提供初始化列表不同。没有初始化列表时，数组元素包含垃圾值。另外，如果您包含初始化列表，其中必须至少有一个初始化值；否则编译器会生成错误消息。我可以用下面这个相当有限的示例来说明这一点。

## 试一试：初始化数组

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
   int value[5] = { 1, 2, 3 };
   int junk [5];

   cout << endl;
   for (int i = 0; i < 5; i++)
      cout << setw(12) << value[i];
   cout << endl;
   for (int i = 0; i < 5; i++)
      cout << setw(12) << junk[i];

   cout << endl;
   return 0;
}
```

在此示例中，您声明了两个数组，第一个数组 value 部分初始化，第二个数组 junk 根本不初始化。程序生成两行输出，在我的计算机上如下所示：

```
1       2       3       0       0
-858993460 -858993460 -858993460 -858993460 -858993460
```

第二行（对应 junk[0] 到 junk[4] 的值）在您的计算机上可能会有所不同。

## 工作原理

数组 value 的前三个值是初始化值，最后两个具有默认值 0。对于 junk，所有值都是无效的，因为您根本没有提供任何初始值。数组元素包含最后使用这些内存位置的程序留在那里的任何值。

将整个数组初始化为零的一种便捷方法是简单地指定一个初始化值为 0。例如：

```
long data[100] = { 0 };      // Initialize all elements to zero
```

该语句声明数组 data，所有一百个元素均初始化为 0。第一个元素由花括号之间的值初始化，其余元素初始化为零，因为您省略了这些元素的值。

您还可以省略数值类型数组的维度，前提是您提供初始化值。数组中的元素数量由您指定的初始化值数量确定。例如，数组声明

```
int value[] = { 2, 3, 4 };
```

定义了一个具有三个元素的数组，其初始值分别为 2、3 和 4。

