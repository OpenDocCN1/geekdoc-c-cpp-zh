

```c
printf ("Simple interest is: %f\nAmount is: %f\n", si, amt);

return 0;

}
```

## 第十三章

## 数组

### [A] 回答以下问题：

- (a) 以下数组声明是否正确？

```c
int a[25];

int size = 10, b[size];
```

答：

不。所有声明均错误。

- (b) 该表达式引用数组的哪个元素？

```c
num[4]
```

答：

第五个元素。

- (c) 这两个表达式中的 5 有什么区别？

(选择正确答案)

```c
int num[5];

num[5] = 11;
```

答：

第一个 5 是数组大小，第二个 5 指数组中的第 5 个元素。

- (d) 如果在初始化数组时尝试放入的值超过了数组大小，会发生什么？

答：

可能导致系统故障

- (e) 如果在初始化数组时放入的元素太少，会发生什么？

答：

未使用的元素将填充为 0 或垃圾值

- (f) 如果给下标超过数组大小的数组元素赋值，会发生什么？

答：

其他数据可能会被覆盖

- (g) 将数组作为参数传递给函数时，实际传递的是什么？

答：

数组的地址

- (h) 如果不初始化静态数组，元素将被设置为什么？

答：

0

- (i) 如果 int s[5] 是一个一维整数数组，以下哪项使用指针表示法引用数组中的第三个元素？

答：

- * (s + 2)

### [B] 尝试以下问题：

- (a) 从键盘输入二十五个数字到数组中。编写一个程序，找出其中有多少个正数、多少个负数、多少个偶数和多少个奇数。

程序：

```c
/* Program to count positive, negative, odd & even nos in an array
*/
#include <stdio.h>
int main()
{
int num[25], i, neg = 0, pos = 0, odd = 0, even = 0;
printf ("Enter 25 elements of array");
for (i = 0; i <= 24; i++)
scanf("%d", &num[i]); /* Array Elements */
for (i = 0; i <= 24; i++)
{
    num[i] < 0 ? neg++ : (pos++); /* conditional operators */
    num[i] % 2 ? odd++ : (even++);
}

printf("Negative elements = %d\n", neg);
printf("Positive elements = %d\n", pos);
printf("Even elements = %d\n", even);
printf("Odd elements = %d\n", odd);
return 0;
}
```

- (b) 如果数组 arr 包含 n 个元素，则编写一个程序来检查 arr[0] = arr[n - 1]、arr[1] = arr[n - 2] 等等。

程序：

```c
/* Program to check if arr[0] = arr[n - 1] and so on */

#include <stdio.h>
int main()
{
int arr[10], i, j;
printf("\nEnter 10 elements of array.\n");
for (i = 0; i <= 9; i++)
scanf ("%d", &arr[i]);
for (i = 0; i <= 4; i++)
{
printf ("arr[%d] and arr[%d] are", i, 10 - (i + 1));

if (arr[i] == arr[10 - (i + 1)])
printf("equal\n");
else
printf("unequal\n");
}
return 0;
}
```

- (c) 编写一个使用指针的程序，在 25 个整数的数组中找到最小的数字。

程序：

```c
/* Program to find smallest element using pointer */
#include <stdio.h>
int main()
{
int arr[25], i, n;
printf("\nEnter 25 elements of array:\n");
for (i = 0; i <= 24; i++)
scanf("%d", &arr[i]);
n = *arr;
for (i = 0; i <= 24; i++)
{
if (* (arr + i) < n)
n = * (arr + i);
}
printf("Smallest number in array is %d\n", n); return 0;
}
```

- (d) 对一组 25 个数字实现图 13.3 中所示的插入排序算法。

![](img/6abeee0f35d3b0591c2a36d9974b1bfa_115_0.png)

```c
/* Insertion Sort */

#include <stdio.h>

int main()
{
int a[25], i, j, k, t;
printf ("\nEnter 25 Numbers:\n");
for (i = 0; i <= 24; i++)
scanf ("%d", &a[i]);
for (i = 1; i <= 24; i++) /* number of passes */
{
t = a[i];
for (j = 0; j < i; j++)
{
if (t < a[j])
{
for (k = i; k >= j; k--)
a[k] = a[k - 1]; /* shift elements to left */
a[j] = t;
break;
}
}
}
printf("\nSorted Numbers are:\n");
for (i = 0; i <= 24; i++)
printf ("%d\n", a[i]);
return 0;
}
```

- (e) 编写一个程序，执行以下任务：

  - 在 main() 中初始化一个包含 10 个元素的整数数组
  - 将整个数组传递给函数 modify()
  - 在 modify() 中将数组的每个元素乘以 3
  - 将控制权返回 main() 并在 main() 中打印新的数组元素

程序：

```c
/* Program to pass the entire array & multiply each element by 3 */
#include <stdio.h>
void modify (int *arr, int n);
int main()
{
int i;
static int array[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
printf ("\nOriginal Array is:\n");
for (i = 0; i < 10; i++)
printf ("%d", array[i]);
modify (array, 10);

printf("\n\nModified Array is: \n");
for (i = 0; i < 10; i++)
printf("%d", array[i]);
return 0;
}
void modify (int *arr, int n)
{
int i;
for (i = 0; i < n; i++)
{
*arr = *arr * 3;
arr++;
}
}
```

- (f) 对以下样本数据集，计算标准差和均值。

  - -6, -12, 8, 13, 11, 6, 7, 2, -6, -9, -10, 11, 10, 9, 2

标准差的公式为

![](img/6abeee0f35d3b0591c2a36d9974b1bfa_117_0.png)

其中 x_i 是数据项，x̄ 是均值。

程序：

```c
/* Computation of standard deviation */

#include <stdio.h>

#include <math.h>

int main()
{
int data[] = {-6, -12, 8, 13, 11, 6, 7, 2, -6, -9, -10, 11, 10, 9, 2};
float sum, xi, std, mean = 0;
int i, n = 15;
sum = 0;
for (i = 0; i <= 14; i++)
sum = sum + data[i];
mean = sum / n;
/* Calculate standard deviation */
sum = 0;
for (i = 0; i <= 14; i++)
sum = sum + pow ((data[i] - mean), 2);
std = sqrt (sum) / n;
for (i = 0; i <= 14; i++)
printf ("%d\t", data[i]);
printf ("\nMean = %f\n", mean);
printf ("Standard Deviation = %f\n", std);
return 0;
}
```

- (g) 当已知三角形的两边及其夹角时，可以使用正弦定理计算三角形的面积。

Area = (1 / 2) ab sin (angle)

给定以下 6 块三角形土地，编写一个程序来计算它们的面积并确定哪块最大。

| 地块编号 | a | b | 角度 |
|---|---|---|---|
| 1 | 137.4 | 80.9 | 0.78 |
| 2 | 155.2 | 92.62 | 0.89 |
| 3 | 149.3 | 97.93 | 1.35 |
| 4 | 160.0 | 100.25 | 9.00 |
| 5 | 155.6 | 68.95 | 1.25 |
| 6 | 149.7 | 120.0 | 1.75 |

程序：

```c
/* Calculate Area = (1 / 2) ab sin (angle) */

#include <stdio.h>

#include <math.h>

int main()
{
float a[6], b[6], angle[6], area[6], largest = 0.0;
int i, plot;
for (i = 0; i <= 5; i++)
{
printf("\nEnter the values of the following data:");
printf("\na%d = ", i + 1);
scanf("%f", &a[i]);
printf("\nb%d = ", i + 1);
scanf("%f", &b[i]);
printf("\nangle%d = ", i + 1);
scanf("%f", &angle[i]);

/* Calculate area */
area[i] = (1.0 / 2) * a[i] * b[i] * sin (angle[i]);

/* Note the largest value of area */
if (area[i] > largest)
{
largest = area[i];
plot = i; /* note the element with largest area */
}
}
/* Print area of all plots */
printf("\n\nEntered Plot dimensions and Area is:\n");
printf("\nPlot No.\t\t a\t\t b\t\t Angle\t\t Area");
for (i = 0; i <= 5; i++)
{
printf("\n%d\t\t\t%.2f\t%.2f\t%.2f\t%.3f", i+1, a[i], b[i], angle[i], area[i]);
}
printf("\nLargest Triangular Area = %.3f", largest);
printf("\na = %.2f\t b = %.2f\t angle = %.2f", a[plot], b[plot], angle[plot]);
return 0;
}
```

- (h) 对以下 n 个数据点 (x, y) 的集合，计算相关系数 r，公式为

r = \frac{\sum xy - \sum x \sum y}{\sqrt{[n \sum x^2 - (\sum x)^2][n \sum y^2 - (\sum y)^2]}}

| x | y |
|---|---|
| 34.22 | 102.43 |
| 39.87 | 100.93 |
| 41.85 | 97.43 |
| 43.23 | 97.81 |
| 40.06 | 98.32 |
| 53.29 | 98.32 |
| 53.29 | 100.07 |
| 54.14 | 97.08 |
| 49.12 | 91.59 |
| 40.71 | 94.85 |
| 55.15 | 94.65 |

程序：

```c
/* Calculation corelation coefficient */
#include <stdio.h>
#include <math.h>
int main()
{
int n = 11, i, j;
float x[11] = {34.22, 39.87, 41.85, 43.23, 40.06, 53.29, 53.29, 54.14, 49.12, 40.71, 55.15};
float y[11] = {102.43, 100.93, 97.43, 97.81, 98.32, 98.32, 100.07, 97.08, 91.59, 94.85, 94.65};
float r;
float sx = 0.0, sxy = 0.0, sy = 0.0, sxs = 0.0, sys = 0.0;
float r1, r2;
for (i = 0; i <= 10; i++)
{
sx = sx + x[i]; /* Summation of X */
sxy = sxy + x[i] * y[i]; /* Summation of XY */
```
