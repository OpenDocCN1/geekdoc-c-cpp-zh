

## 图 3.1 转换程序的编辑数据要求和算法

```c
/*
 * Converts distance in miles to kilometers.
 *
 */

#include <stdio.h>         /* printf, scanf definitions */
#define KMS_PER_MILE 1.609   /* conversion constant */

int
main(void)
{
    double miles;    /* input - distance in miles.    */
    double kms;    /* output - distance in kilometers    */

    /* Get the distance in miles.    */

    /* Convert the distance to kilometers.    */
    /* Distance in kilometers is    */
    /* 1.609 * distance in miles.    */

    /* Display the distance in kilometers.    */

    return (0);
}
```

## 案例研究 计算圆的面积和周长

### 问题

获取圆的半径。计算并显示圆的面积和周长。

### 分析

显然，问题的输入是圆的半径。需要两个输出：圆的面积和周长。这些变量应为 double 类型，因为输入和输出可能包含小数部分。圆的半径与其面积和周长的几何关系如下所示，并附带数据要求。

### 数据要求

### 问题常量

PI 3.14159

### 问题输入

radius /* 圆的半径 */

### 问题输出

area /* 圆的面积 */
circum /* 圆的周长 */

### 相关公式

圆的面积 = π × radius²
圆的周长 = 2π × radius

### 设计

在确定问题的输入和输出后，列出解决问题所需的步骤。请密切关注步骤的顺序。

### 初始算法

- 1. 获取圆的半径。
- 2. 计算面积。
- 3. 计算周长。
- 4. 显示面积和周长。

### 算法细化

接下来细化任何没有明显解决方案的步骤（步骤 2 和 3）。

### 步骤 2 细化

2.1 将 PI * radius * radius 赋值给 area。

### 步骤 3 细化

3.1 将 2 * PI * radius 赋值给 circum。

### 实现

图 3.2 显示了迄今为止的 C 程序。main 函数将初始算法及其细化作为注释列出。要编写最终程序，请将细化（步骤 2.1 和 3.1）转换为 C 代码，并为未定义的步骤（步骤 1 和 4）编写 C 代码。图 3.3 显示了最终程序。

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
```

请输入半径> 5.0
面积是 78.5397
周长是 31.4159

### 测试

图 3.3 中的示例输出为解决方案提供了良好的测试，因为半径值为 5.0 时，相对容易手动计算面积和周长。半径的平方是 25.0，π 约为 3，因此面积值看起来是正确的。周长应该是 π 的 10 倍，这也是一个容易手动计算的数字。

## 案例研究 计算一批平垫圈的重量

程序员利用现有信息的另一种方法是将一个问题的解决方案扩展以解决另一个问题。例如，您可以通过在前一个问题的解决方案基础上构建，轻松解决此问题。

### 问题

您为一家制造平垫圈的五金公司工作。为了估算运输成本，您的公司需要一个程序来计算指定数量平垫圈的重量。

### 分析

平垫圈类似于一个小甜甜圈。要计算单个平垫圈的重量，需要知道其边缘面积、厚度以及所用材料的密度。最后两个数量是问题输入。然而，边缘面积（参见图 3.4）必须从两个作为输入提供的测量值计算得出：垫圈的外径和内径（孔的直径）。在以下数据要求中，我们将垫圈的内半径和外半径（直径的一半）列为程序变量。我们还将边缘面积和一个垫圈的重量（unit_weight）列为程序变量。

### 数据要求

### 问题常量

```
PI 3.14159
```

### 问题输入

```
double hole_diameter /* 孔的直径 */
double edge_diameter /* 外边缘直径 */
double thickness /* 垫圈厚度 */
double density /* 所用材料的密度 */
double quantity /* 制造的垫圈数量 */
```

## 图 3.4 计算平垫圈边缘面积

![](img/944e01ebbdc28f505e9d5f582696b394_133_0.png)

### 问题输出

```
double weight		/* 一批垫圈的重量 */
```

### 程序变量

```
double hole_radius		/* 孔的半径 */
double edge_radius		/* 外边缘半径 */
double rim_area		/* 边缘面积 */
double unit_weight	/* 1 个垫圈的重量 */
```

### 相关公式

圆的面积 = π × 半径²
圆的半径 = 直径 / 2
边缘面积 = 外圆面积 - 孔面积
单位重量 = 边缘面积 × 厚度 × 密度

### 设计

接下来我们列出算法，然后是步骤 3 和 4 的细化。

### 初始算法

- 1. 获取垫圈的内径、外径和厚度。
- 2. 获取材料密度和制造的垫圈数量。
- 3. 计算边缘面积。
- 4. 计算一个平垫圈的重量。
- 5. 计算一批垫圈的重量。
- 6. 显示一批垫圈的重量。

### 步骤 3 细化

```
3.1 计算 hole_radius 和 edge_radius。
3.2 rim_area 是 PI * edge_radius * edge_radius - PI * hole_radius * hole_radius
```

### 步骤 4 细化

```
4.1 unit_weight 是 rim_area * thickness * density
```

### 实现

要编写此程序，请编辑数据要求以编写变量声明，
并使用带有细化的初始算法作为可执行语句的起点。图 3.5 显示了 C 程序。

## 图 3.5 平垫圈程序

```
1. /*
2.  * Computes the weight of a batch of flat washers.
3.  */
4. 
5. #include <stdio.h> /* printf, scanf definitions */
6. #define PI 3.14159
7. 
8. int
9. main(void)
10. {
11.    double hole_diameter; /* input - diameter of hole */
12.    double edge_diameter; /* input - diameter of outer edge */
13.    double thickness; /* input - thickness of washer */
14.    double density; /* input - density of material used */
15.    double quantity; /* input - number of washers made */
16.    double weight; /* output - weight of washer batch */
17.    double hole_radius; /* radius of hole */
18.    double edge_radius; /* radius of outer edge */
19.    double rim_area; /* area of rim */
20.    double unit_weight; /* weight of 1 washer */
21. 
22.   /* Get the inner diameter, outer diameter, and thickness.*/
23.   printf("Inner diameter in centimeters> ");
24.   scanf("%lf", &hole_diameter);
25.   printf("Outer diameter in centimeters> ");
26.   scanf("%lf", &edge_diameter);
27.   printf("Thickness in centimeters> ");
28.   scanf("%lf", &thickness);
29. 
30.   /* Get the material density and quantity manufactured. */
31.   printf("Material density in grams per cubic centimeter> ");
32.   scanf("%lf", &density);
33.   printf("Quantity in batch> ");
34.   scanf("%lf", &quantity);
35. 
36.   /* Compute the rim area. */
37.   hole_radius = hole_diameter / 2.0;
38.   edge_radius = edge_diameter / 2.0;
```
