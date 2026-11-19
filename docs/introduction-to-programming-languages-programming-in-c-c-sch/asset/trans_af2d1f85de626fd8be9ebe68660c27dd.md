

```cpp
void main() {
 string cat1 = "Max", cat2, temp; int length;
 cout << "please enter a name for a cat" << endl;
 cin >> cat2;
 temp = cat1; cat1 = cat2; cat2 = temp; // swap the names of cat1 & cat2
 // One can also treat the string as an array of characters
 length = cat1.size();
 cout << "The length of cat1 is: " << length << endl;
 for (int i = 0; i < length; i++)
 cout << cat1[i];
 cout << endl;
 }
```

请注意，我们不需要使用 strcpy；相反，可以直接使用赋值 cat1 = cat2 将 cat2 的内容复制到 cat1 中。与使用 strlen(cat1) 或 sizeof cat1 不同，我们使用 cat1.size()，其中 cat1 是一个对象，.size() 是该对象的成员函数。我们将在下一章详细讨论类和对象。程序的控制台输出如下：

![](img/2d62ff58ee858b9744f03ead2bbceaf2_82_0.png)

## 2.4.4 常量

大多数编程语言都允许声明常量。然而，其实现取决于语言定义和编译器技术。

C/C++ 提供了三种不同的引入常量的方式：

- **宏**：如第 1.4.2 节所述，我们可以使用宏定义来引入常量。常量会在预处理时替换名称。宏常量的优点是效率高。小常量可能适合立即数类型的机器指令，从而节省一次内存访问。缺点是宏的定义方式与变量的声明和初始化方式不同（非正交）。
- **const 限定符**：常量是程序不可修改的“变量”。优点是常量的声明和初始化方式与变量相同（正交）。然而，访问常量需要内存访问（较慢）。我们将在本节讨论这种常量。
- **枚举常量**：我们可以通过定义枚举类型变量来引入常量。该主题将在下一节讨论。

在 C/C++ 中引入常量的最简单方法是在变量声明前使用限定符 const。

```cpp
const int min = 5, max = 100, pi = 3.14159265358979;
const char x = 'a', y = 's';
```

常量提高了程序的可读性。例如，语句
if (x >= min && x <= max) x = x*x*pi;
比下面的语句更容易理解：

```cpp
if (x >= 5 && x <= 100) x = x*x*3.14159265358979;
```

常量还能防止我们犯语义错误。例如，如果我们尝试在如下语句中修改常量：

```cpp
max = max + 10;
```

编译器会报编译错误，因为 max 是常量。

由限定符 const 定义的常量实际上是一个“常量变量”，因此它具有内存地址。我们可以对常量应用解引用运算符。例如，语句

```cpp
temp = &max;
```

将把常量 max 的内存地址放入指针变量 temp 中。

在下面的示例中，我们演示了如果能绕过编译器的检查，甚至可以修改常量变量。

```cpp
void main() {
    const int max = 100;
    int *temp;
    // temp is a pointer to an integer
    //max = max + 10;    // Compilation error would occur
    temp = &max;         // assign the address of max to temp
    *temp = *temp + 10;  // max is modified through pointer temp
    printf("max = %d\n", max); // The output is: max = 110
}
```

自检问题：如果我们使用 “#define max 100” 来定义常量，会发生什么？语句 “temp = &max;” 会起作用吗？

通过这个示例，我们可以看到，由 const 限定符定义的常量实际上是一个变量。

它具有内存位置和内存地址，我们可以使用 & 运算符来获取其地址。

使用了编译器保护。如果你尝试修改 const 变量，将会发生编译错误。在某些编译器版本中，会给出警告而不是错误。

如果你能绕过编译器，它是可以被修改的；例如，使用别名，你可以修改 const 变量。

## 2.4.5 枚举类型

我们已经讨论了 C/C++ 中预定义的数据类型。大多数现代编程语言也提供机制（类型构造器），允许程序员定义更复杂的数据类型。我们将在本节讨论枚举类型，并在后续章节讨论其他复杂数据类型。

枚举类型通常用于可以取可枚举的有序值集合的变量。这些值中的每一个都被赋予一个名称，我们使用名称来访问对应的值。这些名称与从 0 开始的整数值关联。每个枚举类型都是一个不同的数据类型。

C/C++ 中的枚举类型使用关键字 enum 定义。例如：

```cpp
#include <stdio.h>
typedef enum {
    Sun, Mon, Tue, Wed, Thu, Fri, Sat
} Days;
Days x = Sun, y = Sat;
void main (void) {
while (x <= y) {
printf("%x = %d\t", x);
x++;
}
printf("\n");
}
```

Days 中的名称（常量）未初始化，整数将从 0 开始按给定顺序与每个名称关联。因此，上述类型定义定义了七个等价于以下内容的常量：

```cpp
const int Sun = 0;
const int Mon = 1;
const int Tue = 2;
const int Wed = 3;
const int Thu = 4;
const int Fri = 5;
const int Sat = 6;
```

程序的输出是

```
x = 0 x = 1 x = 2 x = 3 x = 4 x = 5 x = 6
```

我们也可以在定义中初始化名称。例如，如果我们按以下方式定义 Days

```cpp
typedef enum {
Sun = 1, Mon = 2, Tue = 3, Wed = 4, Thu = 5, Fri = 6, Sat = 7
} Days;
```

那么程序的输出将是

```
x = 1 x = 2 x = 3 x = 4 x = 5 x = 6 x = 7
```

我们现在展示一个更长的示例，演示枚举类型的用法。

```cpp
#include <stdio.h>
#include <time.h>
typedef enum {
red, amber, green
} traffic_light;
void sleep(int wait); // forward declaration
main() {
traffic_light x = red;
printf("Red:\tStop!\n");
while (1) {
switch (x) {
case amber:
sleep(1); //sleep 1 second
x = red;
printf("Red:\tStop!\n"); break;
case red:
    sleep(6); //sleep 6 second
    x = green;
    printf("Green:\tGo>>>\n"); break;
case green:
    sleep(12); //sleep 12 second
    x = amber; printf("Amber:\tBrake...\n");
}
}
void sleep(int wait) { // Sleep for a specified number of seconds.
    clock_t goal; // clock_t defined in <time.h>
    goal = wait * CLOCKS_PER_SEC + clock();
    while( goal > clock() )
}
}
```

在这个程序中，我们定义了一个名为 traffic_light 的枚举类型，包含三个可能的值：red、amber 和 green。我们可以改用 int 类型。然而，程序的可读性会降低且容易出错。输出快照如下所示。

```
Red: Stop!
Green: Go>>>
Amber: Brake...
Red: Stop!
Green: Go>>>
Amber: Brake...
...
```

在这个示例中，<time.h> 中的时间函数 clock() 用于获取从给定点开始的时钟周期数。该函数可用于测量任意两点之间的时间。例如，以下代码片段可以测量函数 foo() 所用的时间。

```cpp
c1 = clock(); // time stamp 1
foo();
c2 = clock(); // time stamp 2
interval = (double) (c2 - c1) / CLOCKS_PER_SEC; // time difference
```

此示例中计算的时间差以秒为单位。该方法的精度为 0.001 秒。

还有另一个时间函数 time() 可用于以秒为单位测量时间。以下代码展示了时间函数及其他相关函数的用法：

```cpp
#include <stdio.h>
#include <time.h>
main() {
int n; time_t start, finish; double result, duration;
time( &start ); // get the initial time
for( n = 0; n < 90000000; n++ )
result = 3.1415 * 2.23;
time( &finish ); // get the end time
duration = difftime( finish, start ); // compute difference
printf( "\nThe program takes %2.4f seconds\n", duration );
}
```

## 2.5 复合数据类型

在本节中，我们讨论由多种数据类型组成的复合数据类型，包括结构体、联合体、结构体数组、由指针连接的结构体链表以及文件类型。

### 2.5.1 结构体类型和填充

结构体使用关键字 struct 创建。定义结构体类型的一般方式是

```cpp
struct type_name {
    type field1;
    type field2;
    ...
    type fieldn;
} struct_variable_name;
```

例如：

```cpp
struct stype {
    char ch;
    int x;
} u, v; // We can declare variables of the type here.
void main() {
    struct stype s, t; // We can use the type to declare variables here too.
    ... // The keyword struct must be used before type name.
}
```

现在我们将学习一个带有结构体类型的示例。

```cpp
struct Contact { // define a type that can hold a person's detail
    char name[30];
    long phone;
    char email[30];
};
void main() {
    struct Contact x, y, z;
    strcpy(x.name, "Mike Smith");
    x.phone = 9650022;
    strcpy(x.email, "mike.smith@asu.edu");
    strcpy(y.name, "Jane Miller");
    y.phone = 9650055;
    strcpy(y.email, "jane.miller@asu.edu");
}
```

