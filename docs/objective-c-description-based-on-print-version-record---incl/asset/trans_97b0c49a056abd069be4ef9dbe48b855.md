

## 遍历数组

数组和循环是绝配。数组存储一组数据，而循环允许你遍历这些数据集。遍历数组中长数据集是计算机擅长的事情之一。

例如，如果你有一个学生成绩数组并想求平均值，可以使用 for 循环。

```c
int student_index, scores[5] =
{ 92, 73, 57 , 98 , 89 };
float sum = 0;
```

```c
for (student_index = 0, sum = 0;
student_index < 5; student_index++)
{
sum += scores[student_index];
}
```

```c
printf("Average score is %2.1f",
sum / 5);
```

### 遍历数组：

- 1. 创建一个名为 arrayloop.m 的新程序。
- 2. 在 arrayloop.m 中，输入清单 3.5 所示的代码。该代码创建 scores 数组并对其进行初始化。
- 3. 添加代码以求和数组中所有元素并计算平均值（清单 3.6）。
- 4. 保存 arrayloop.m。
- 5. 运行 arrayloop.m 程序。你应该看到以下内容：Average score is 81.8

```c
#include <stdio.h>
int main()
{
 int student_index, scores[5] =
 { 92 , 73 , 57 , 98 , 89 };
 float sum = 0;
 .
 .
 return 0;
}
```

清单 3.5 启动 arrayloop.m。

```c
#include <stdio.h>
int main()
{
 int student_index, scores[5] =
 { 92 , 73 , 57 , 98 , 89 };
 float sum = 0;
 for (student_index = 0, sum = 0;
 student_index < 5; student_index++)
 {
 sum += scores[student_index];
 }
 printf("Average score is %2.1f",
 sum / 5);
 return 0;
}
```

清单 3.6 arrayloop.m 程序。

## 创建二维数组

迄今为止，我们一直在使用一维数组，但也可以创建多维数组。访问一维数组中的元素方式为 array[element_number]，而访问二维数组中的元素方式为 array[row][column]。

例如，如果你有一个包含三次测试学生成绩的数组，并想求每次测试的平均分，可以使用二维数组。使用花括号中的嵌套列表初始化二维数组，并使用嵌套 for 循环遍历列表：

```c
int test_index, student_index,
    scores[3][5] = {
        { 92, 73, 57, 98, 89 },
        { 88, 76, 23 , 95 , 72 },
        { 94 , 82 , 63 , 99 , 94 }
    };
float sum;
for (test_index = 0; test_index < 3;
     test_index++)
{
    for (student_index = 0, sum = 0;
         student_index < 5; student_index++)
    {
        sum +=
        scores[test_index][student_index];
    }
    printf(
        "Average for test %i is %2.1f.\n",
        test_index + 1, sum / 5);
}
```

### 创建二维数组：

- 1. 创建一个名为 array2.m 的新程序。
- 2. 在 array2.m 中，输入清单 3.7 所示的代码。该代码创建一个数组并遍历每一行。
- 3. 添加代码以遍历每一列并显示每次测试的平均值（清单 3.8）。
- 4. 保存 array2.m
- 5. 运行 array2.m 程序。你应该看到以下内容：
    - Average for test 1 is 81.8
    - Average for test 2 is 70.8
    - Average for test 3 is 86.4

```c
#include <stdio.h>
int main()
{
  int test_index, student_index,
      scores[3][5] = {
      { 92, 73, 57, 98, 89 },
      { 88 , 76 , 23 , 95 , 72 },
      { 94 , 82 , 63 , 99 , 94 }
  };
  float sum;
  for (test_index = 0; test_index < 3;
      test_index++)
  {
    .
    .
    .
  }
  return 0;
}
```

清单 3.7 启动 array2.m。

```c
#include <stdio.h>
int main()
{
  int test_index, student_index,
      scores[3][5] = {
      { 92 , 73 , 57 , 98 , 89 },
      { 88 , 76 , 23 , 95 , 72 },
      { 94 , 82 , 63 , 99 , 94 }
  };
  float sum;
  for (test_index = 0; test_index < 3;
      test_index++)
  {
    for (student_index = 0, sum = 0;
        student_index < 5; student_index++)
    {
      sum +=
          scores[test_index][student_index];
    }
    printf("Average for test %i is %2.1f.\n",
        test_index + 1, sum / 5);
  }
  return 0;
}
```

清单 3.8 array2.m 程序。

## 使用指针

指针保存数据项在内存中的地址。通过在指针前加上星号 (*) 来声明指针：

```c
int integer, *pointer;
```

然后可以使用 & 运算符获取内存中变量的地址并将其赋给指针：

```c
integer = 1;
```

```c
pointer = &integer;
```

再次使用星号，可以引用指针指向的数据：

```c
*pointer = 2;
```

### 使用指针：

- 1. 创建一个名为 pointers.m 的新程序。
- 2. 在 pointers.m 中，输入清单 3.9 所示的代码。该代码创建指针并将其赋为名为 integer 的变量的地址。
- 3. 向指针指向的内存位置赋予新值并显示该位置存储的数据（清单 3.10）。
- 4. 保存 pointers.m。
- 5. 运行 pointers.m 程序。你应该看到以下内容：The value of the integer is: 2

```c
#include <stdio.h>
int main()
{
 int integer, *pointer;

 integer = 1;

 pointer = &integer;
 .
 .
 .
 return 0;
}
```

清单 3.9 启动 pointers.m。

```c
#include <stdio.h>
int main()
{
 int integer, *pointer;

 integer = 1;

 pointer = &integer;

 *pointer = 2;

 printf(
 "The value of the integer is: %i",
 "pointer");

 return 0;
}
```

清单 3.10 pointers.m 程序。

## 使用指针运算

如果指向内存中一个接一个排列的项目（例如数组中的项目），可以递增或递减指针以指向下一个或上一个项目。例如，以下示例通过递增指针先打印数组中的第一个数字，然后打印第二个数字：

```c
float values[4] = {0.0, 1.0, 2.0,
3.0};
float *pointer = &values[0];
printf("*pointer = %2.1f\n", *pointer);
printf("*++pointer) = %2.1f",
*(++pointer));
```

### 使用指针运算：

- 1. 创建一个名为 pointermath.m 的新程序。
- 2. 在 pointermath.m 中，输入清单 3.11 所示的代码。该代码只是将指针指向数组中的第一个项目并打印它。
- 3. 添加代码以递增指针并显示数组中的下一个元素（清单 3.12）。
- 4. 保存 pointermath.m。
- 5. 运行 pointermath.m 程序。你应该看到以下内容：
    *pointer = 0.0
    *++pointer) = 1.0

```c
#include <stdio.h>
int main()
{
    float values[4] = {0.0, 1.0, 2.0,
    3.0};
    float *pointer = &values[0];
    printf("*pointer = %2.1f\n", *pointer);
    .
    .
    .
}
```

清单 3.11 启动 pointermath.m。

```c
#include <stdio.h>
int main()
{
    float values[4] = {0.0, 1.0, 2.0,
    3.0};
    float *pointer = &values[0];
    printf("*pointer = %2.1f\n", *pointer);
    printf("*++pointer) = %2.1f",
    *(++pointer));
    return 0;
}
```

清单 3.12 pointermath.m 程序。

```c
#include <stdio.h>
int main()
{
    double values[10];
    double *pointer = values;
    pointer[2] = 3.14159;
    .
    .
    .
}
```

清单 3.13 启动 pointersarray.m。

```c
#include <stdio.h>
int main()
{
    double values[10];
    double *pointer = values;
    pointer[2] = 3.14159;
    printf("values[2] = %10.6f",
           values[2]);
    return 0;
}
```

清单 3.14 pointersarray.m 程序。

## 指针与数组互换

在 Objective-C 中，数组名和指针在很多方面可以互换。例如，可以创建一个数组，将数组名赋给指针，并像使用数组名一样使用指针。

```c
double values[10];
double *pointer = values;
pointer[2] = 3.14159;
```

### 将数组用作指针：

- 1. 创建一个名为 pointerarray.m 的新程序。
- 2. 在 pointersarray.m 中，输入清单 3.13 所示的代码。该代码创建一个数组并将数组名赋给指针。
- 3. 添加代码以显示所赋值元素的值。（清单 3.14）。
- 4. 保存 pointersarray.m。
- 5. 运行 pointersarray.m 程序。你应该看到以下内容：values[2] = 3.141590

## 使用字符串

你可能认为 Objective-C 自带字符串数据类型，类似于内置类型 Float 和 char，但实际上并没有。相反，Objective-C 使用 Foundation 类 NSString。

首先包含 Foundation 类（这意味着在 Windows、Linux 和 UNIX 上必须使用 makefile）；然后可以创建 NSString 类的字符串对象。与所有 Objective-C 对象一样，你会得到对象的指针，并可以像这样初始化字符串：

```c
#include <Foundation/Foundation.h>

NSString *helloString =
@"Hello there. ";
```

引号前的 @ 符号表示你想使用 Objective-C 风格的字符串，而不是默认的 C 风格字符串（Objective-C 字符串内置的功能比 C 字符串强大得多）。

### 使用 Objective-C 字符串：

- 1. 创建一个名为 string.m 的新项目。
- 2. 在 string.m 中，输入清单 3.15 所示的代码以创建和显示字符串。要使用 printf() 打印字符串，需要通过向其发送 cString 消息将字符串转换为 C 风格字符串（以这种方式向 Objective-C 对象发送消息即可与之通信）。

```c
#include <stdio.h>
#include <Foundation/Foundation.h>

int main(void)
{
    NSString *helloString =
        @"Hello there. ";

    printf("%s\n", [helloString cString]);
    return 0;
}
```

清单 3.15 创建 string.m。

