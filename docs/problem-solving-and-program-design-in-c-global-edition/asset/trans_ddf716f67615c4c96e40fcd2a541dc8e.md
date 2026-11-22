

## 图 10.14 显示带有联合类型组件的结构的函数

```
void
print_hair_info(hair_info_t hair) /* input - structure to display */
{
    if (hair.bald) {
        printf("Subject is bald");
        if (hair.h.wears_wig)
            printf(", but wears a wig.\n");
        else
            printf(" and does not wear a wig.\n");
    } else {
        printf("Subject's hair color is %s.\n", hair.h.color);
    }
}
```

## 图 10.15 参数 hair 的两种解释

![](img/e2e5ec857f54673e4aa2136a3f11f564_629_0.png)

计算其面积和周长所需。然后，我们定义一个联合类型，为每种图形类型包含一个组件。最后，我们定义一个结构，它既包含联合类型的一个组件，也包含一个值表示联合的哪种解释是正确的。请注意，所有处理 figure_t 数据的函数都包含 switch 语句，以根据 shape 组件的值选择 fig 组件的有效视图。在函数 compute_area 中，switch 语句的 default 情况会打印一条错误消息。只要满足函数的前置条件，这条消息就永远不会出现。

## 图 10.16 计算几何图形面积和周长的程序

```
/*
 * Computes the area and perimeter of a variety of geometric figures.
 */
#include <stdio.h>
#define PI 3.14159
/* Types defining the components needed to represent each shape.     */
typedef struct {
    double area,
             circumference,
             radius;
} circle_t;
typedef struct {
    double area,
             perimeter,
             width,
             height;
} rectangle_t;
typedef struct {
    double area,
             perimeter,
             side;
} square_t;
/* Type of a structure that can be interpreted a different way for
   each shape                                                       */
typedef union {
    circle_t     circle;
    rectangle_t  rectangle;
    square_t     square;
} figure_data_t;
/* Type containing a structure with multiple interpretations along with
   a component whose value indicates the current valid interpretation */
typedef struct {
    char         shape;
    figure_data_t fig;
} figure_t;
```

## 图 10.16（续）

```
figure_t get_figure_dimensions(void);
figure_t compute_area(figure_t object);
figure_t compute_perim(figure_t object);
void print_figure(figure_t object);

int
main(void)
{

    figure_t onefig;

    printf("Area and Perimeter Computation Program\n");
    for (onefig = get_figure_dimensions();
        onefig.shape != 'Q';
        onefig = get_figure_dimensions()) {
        onefig = compute_area(onefig);
        onefig = compute_perim(onefig);
        print_figure(onefig);
    }

    return (0);
}

/*
 * Prompts for and stores the dimension data necessary to compute a
 * figure's area and perimeter. Figure returned contains a 'Q' in the
 * shape component when signaling end of data.
 */
figure_t
get_figure_dimensions(void)
{
    figure_t object;

    printf("Enter a letter to indicate the object shape or Q to quit.\n");
    printf("C (circle), R (rectangle), or S (square) > ");
    object.shape = getchar();

    switch (object.shape) {
    case 'C':
    case 'c':
```

## 图 10.16（续）

```
printf("Enter radius> ");
scanf("%lf", &object.fig.circle.radius);
break;
case 'R':
case 'r':
    printf("Enter height> ");
    scanf("%lf", &object.fig.rectangle.height);
    printf("Enter width> ");
    scanf("%lf", &object.fig.rectangle.width);
    break;
case 'S':
case 's':
    printf("Enter length of a side> ");
    scanf("%lf", &object.fig.square.side);
    break;
default: /* Error is treated as a QUIT */
    object.shape = 'Q';
}
return (object);
}
/* Computes the area of a figure given relevant dimensions. Returns
 * figure with area component filled.
 *
 * Pre: value of shape component is one of these letters: CcRrSs
 * necessary dimension components have values
 */
figure_t
compute_area(figure_t object)
{
    switch (object.shape) {
    case 'c':
    case 'C':
        object.fig.circle.area = PI * object.fig.circle.radius *
    break;
```

## 图 10.16（续）

```
case 'R':
case 'r':
    object.fig.rectangle.area = object.fig.rectangle.height *
    object.fig.rectangle.width;
    break;
case 'S':
case 's':
    object.fig.square.area = object.fig.square.side *
    object.fig.square.side;
    break;
default:
    printf("Error in shape code detected in compute_area\n");
}
return (object);
}
/* Code for compute_perim and print_figure goes here */
```

## 10.6 节练习

### 自我检查

- 1. 确定存储 hair_info_t 类型结构所需的字节数，假设整数占两个字节，字符占一个字节。当组件 wears_wig 为真时，实际使用了多少空间？

### 编程

- 1. 编写函数 compute_perim 和 print_figure 以完成图 10.16 中的程序。

## 10.7 常见编程错误

当程序员操作结构类型时，最常见的错误是错误使用所选用于处理的组件。使用直接选择运算符 (.) 时，始终要注意所选组件的类型，并以与其类型一致的方式使用其值。例如，如果所选组件是一个数组，将其作为输出参数传递给函数不需要应用取地址运算符。

如果在函数中使用结构输出参数，可以通过使用间接组件选择运算符 (->) 来避免将间接运算符 (*) 与直接组件选择运算符 (.) 组合使用时相关的运算符优先级问题。

C 允许在赋值语句中使用结构类型值作为函数参数和函数结果，因此人们很容易忘记这些类型的表达式不能作为相等比较器的操作数或 printf 和 scanf 的参数。您可以从结构中选择简单组件在这些上下文中使用，也可以编写自己的类型特定相等和 I/O 函数。

使用联合类型时，引用当前无效的组件很容易发生。将联合放在另一个包含值指示联合哪种解释是正确的组件的结构中是有帮助的。然后，所有对联合的操作都可以放在 if 或 switch 语句中，这些语句根据关联结构组件的值引用联合组件。

## 章节复习

- 1. C 允许用户定义由多个命名组件组成的类型。
- 2. 结构的组件通过在结构变量名和组件名之间放置直接组件选择运算符 (.) 来引用。
- 3. 结构化输出参数的组件通过在结构变量名和组件名之间放置间接组件选择运算符 (->) 来引用。
- 4. 用户定义的结构类型可以在大多数内置类型有效的情况下使用。结构化值可以作为函数参数和函数结果，并可以使用赋值运算符复制；结构类型在变量、结构组件和数组的声明中都是合法的。
- 5. 结构化值不能使用 == 和 != 运算符进行相等比较。
- 6. 结构类型在数据抽象中起着重要作用：您可以通过将类型的所有必要运算符实现为函数来创建抽象数据类型 (ADT)。
- 7. 在联合类型变量中，结构组件在内存中重叠。

## 新的 C 构造

| 构造 | 效果 |
| :--- | :--- |
| **结构类型定义**<br>`typedef struct {`<br>` char name[20];`<br>` int quantity;`<br>` double price;`<br>`} part_t;` | 定义了结构类型 `part_t`，带有可以存储字符串和两个数字的组件，一个是 `int` 类型，一个是 `double` 类型。 |
| **声明变量以保存一个结构或结构数组**<br>`part_t nuts, bolts, parts_list[40];`<br>`part_t mouse = {"serial mouse", 30, 145.00};` | `nuts`、`bolts` 和 `mouse` 是 `part_t` 类型的结构化变量；`parts_list` 是 40 个这样的结构的数组。`mouse` 的三个组件在其声明中初始化。 |
| **组件引用**<br>`cost = nuts.quantity * nuts.price;`<br>`printf(` | |

