

## 图 3.1 转换程序的编辑数据要求和算法

```c
/*
 * Converts distance in miles to kilometers.
 */
#include <stdio.h>    /* printf, scanf definitions */
#define KMS_PER_MILE 1.609    /* conversion constant */

int
main(void)
{
   double miles;    /* input - distance in miles.    */
   double kms;    /* output - distance in kilometers */

   /* Get the distance in miles.    */
   /* Convert the distance to kilometers. */
   /* Distance in kilometers is
      1.609 * distance in miles.    */
   /* Display the distance in kilometers. */

   return (0);
}
```

## 案例研究 计算圆的面积和周长

### 问题

Get the radius of a circle. Compute and display the circle's area and circumference.

### 分析

Clearly, the problem input is the circle's radius. Two outputs are requested: the circle's area and circumference. These variables should be type double because the inputs and outputs may contain fractional parts. The geometric relationships of a circle's radius to its area and circumference are listed below, along with the data requirements.

## 数据要求

### 问题常量

PI 3.14159

### 问题输入

radius /* 圆的半径 */

### 问题输出

area /* 圆的面积 */
circum /* 圆的周长 */

### 相关公式

圆的面积 = π × 半径²
圆的周长 = 2π × 半径

## 设计

在确定问题的输入和输出后，列出解决问题所需的步骤。请密切关注步骤的顺序。

### 初始算法

- 1. 获取圆的半径。
- 2. 计算面积。
- 3. 计算周长。
- 4. 显示面积和周长。

## 算法细化

接下来细化任何没有明显解决方案的步骤（步骤 2 和 3）。

### 步骤 2 细化

2.1 将 PI * radius * radius 赋值给 area。

### 步骤 3 细化

3.1 将 2 * PI * radius 赋值给 circum。

## 实现

图 3.2 显示了目前为止的 C 程序。main 函数将初始算法及其细化作为注释列出。要编写最终程序，请将细化（步骤 2.1 和 3.1）转换为 C 代码，并为未细化的步骤（步骤 1 和 4）编写 C 代码。图 3.3 显示了最终程序。

## 图 3.2 圆程序大纲

```c
/*
 * Calculates and displays the area and circumference of a circle
 */
#include <stdio.h> /* printf, scanf definitions */
#define PI 3.14159

int
main(void)
{
   double radius; /* input - radius of a circle */
   double area; /* output - area of a circle */
   double circum; /* output - circumference */

   /* Get the circle radius */

   /* Calculate the area */
   /* Assign PI * radius * radius to area. */

   /* Calculate the circumference */
   /* Assign 2 * PI * radius to circum */

   /* Display the area and circumference */

   return (0);
}
```

## 图 3.3 计算圆的面积和周长

```c
/*
 * Calculates and displays the area and circumference of a circle
 */
#include <stdio.h> /* printf, scanf definitions */
#define PI 3.14159

int
main(void)
{
   double radius; /* input - radius of a circle */
   double area; /* output - area of a circle */
   double circum; /* output - circumference */
   /* Get the circle radius */
   printf("Enter radius> ");
   scanf("%lf", &radius);
   /* Calculate the area */
   area = PI * radius * radius;
   /* Calculate the circumference */
   circum = 2 * PI * radius;
   /* Display the area and circumference */
   printf("The area is %.4f\n", area);
   printf("The circumference is %.4f\n", circum);
   return (0);
}

Enter radius> 5.0
The area is 78.5397
The circumference is 31.4159
```

## 测试

图 3.3 中的示例输出为解决方案提供了良好的测试，因为半径为 5.0 时，手动计算面积和周长相对容易。半径的平方是 25.0，而 \(\pi\) 约为 3，因此面积值看起来是正确的。周长应该是 \(\pi\) 的 10 倍，这也是一个手动计算容易的数字。

## 案例研究 计算一批平垫圈的重量

程序员利用现有信息的另一种方式是 *将一个问题的解决方案扩展以解决另一个问题*。例如，你可以通过在前一个问题的解决方案基础上构建，轻松解决这个问题。

### 问题

你为一家制造平垫圈的五金公司工作。为了估算运输成本，你的公司需要一个程序来计算指定数量平垫圈的重量。

### 分析

平垫圈类似一个小甜甜圈。要计算单个平垫圈的重量，需要知道其边缘面积、厚度以及所用材料的密度。最后两个数量是问题输入。然而，边缘面积（参见图 3.4）必须从作为输入提供的两个测量值计算得出：垫圈的外径和内径（孔的直径）。

在以下数据要求中，我们将垫圈的内径和外径（直径的一半）列为程序变量。我们还将一个垫圈的边缘面积和重量（unit_weight）列为程序变量。

## 数据要求

### 问题常量

PI 3.14159

### 问题输入

```c
double hole_diameter /* diameter of hole */
double edge_diameter /* diameter of outer edge */
double thickness /* thickness of washer */
double density /* density of material used */
double quantity /* number of washers made */
```

## 图 3.4 计算平垫圈的边缘面积

![](img/e2e5ec857f54673e4aa2136a3f11f564_133_0.png)

### 问题输出

```c
double weight	/* weight of batch of washers */
```

### 程序变量

```c
double hole_radius	/* radius of hole */
double edge_radius	/* radius of outer edge */
double rim_area		/* area of rim */
double unit_weight	/* weight of 1 washer */
```

### 相关公式

圆的面积 = π × 半径²
圆的半径 = 直径 / 2
边缘面积 = 外圆面积 - 孔面积
单位重量 = 边缘面积 × 厚度 × 密度

## 设计

接下来我们列出算法，然后是步骤 3 和 4 的细化。

### 初始算法

- 1. 获取垫圈的内径、外径和厚度。
- 2. 获取材料密度和制造的垫圈数量。
- 3. 计算边缘面积。
- 4. 计算一个平垫圈的重量。
- 5. 计算一批垫圈的重量。
- 6. 显示一批垫圈的重量。

### 步骤 3 细化

3.1 计算 hole_radius 和 edge_radius。

```
3.2 rim_area is PI * edge_radius * edge_radius - PI * hole_radius * hole_radius
```

### 步骤 4 细化

```
4.1 unit_weight is rim_area * thickness * density
```

## 实现

要编写此程序，请编辑数据要求以编写变量声明，并使用带有细化的初始算法作为可执行语句的起点。图 3.5 显示了 C 程序。

## 图 3.5 平垫圈程序

```c
/*
 * Computes the weight of a batch of flat washers.
 */
#include <stdio.h> /* printf, scanf definitions */
#define PI 3.14159

int
main(void)
{
   double hole_diameter; /* input - diameter of hole */
   double edge_diameter; /* input - diameter of outer edge */
   double thickness; /* input - thickness of washer */
   double density; /* input - density of material used */
   double quantity; /* input - number of washers made */
   double weight; /* output - weight of washer batch */
   double hole_radius; /* radius of hole */
   double edge_radius; /* radius of outer edge */
   double rim_area; /* area of rim */
   double unit_weight; /* weight of 1 washer */

   /* Get the inner diameter, outer diameter, and thickness.*/
   printf("Inner diameter in centimeters> ");
   scanf("%lf", &hole_diameter);
   printf("Outer diameter in centimeters> ");
   scanf("%lf", &edge_diameter);
   printf("Thickness in centimeters> ");
   scanf("%lf", &thickness);

   /* Get the material density and quantity manufactured. */
   printf("Material density in grams per cubic centimeter> ");
   scanf("%lf", &density);
   printf("Quantity in batch> ");
   scanf("%lf", &quantity);

   /* Compute the rim area. */
   hole_radius = hole_diameter / 2.0;
   edge_radius = edge_diameter / 2.0;
```

