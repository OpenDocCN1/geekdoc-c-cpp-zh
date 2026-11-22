

本页故意留空

## 指针运算

C允许对指针操作数应用加法和减法运算符，前提是指针引用数组的元素。如果p是指向数组元素的指针，则表达式
p + 1
的值完全取决于一个数组元素所占用的内存块的大小。C保证，如果p是数组第n个元素的地址，那么p + 1是第n + 1个元素的地址。

### 图A.1 指针运算示例

```
typedef struct {
    char name[STRSIZE];        /* equatorial diameter in km */
    double diameter;           /* number of moons */
    int moons;                 /* years to orbit sun once */
    double orbit_time,         /* hours to complete one revolution on axis */
           rotation_time;      /* */
} planet_t;
. . .
planet_t pl[2] = {{"Earth", 12713.5, 1, 1.0, 24.0},
                 {"Jupiter", 142800.0, 4, 11.9, 9.925}};
```

### 图A.1（续）

```
int nm[5] = { 4, 8, 10, 16, 22};
planet_t *p;
int *np;

p = pl + 1;
np = nm + 1;
printf("sizeof (planet_t) = %d    sizeof (int) = %d\n",
       sizeof (planet_t), sizeof (int));
printf("pl = %d    nm = %d\n", pl, nm);
printf("p = %d (pl + %d)    ", p, (int)p - (int)pl);
printf("np = %d (nm + %d)\n", np, (int)np - (int)nm);
printf("p - pl = %d\n", p - pl);
```

下面的示例说明了上下文在指针表达式求值中的作用。在图A.1中，我们的示例使用两个数组：pl，它是指针数组；nm，它是整数数组。图A.2显示了指针p和np在分别被赋值为pl和nm加1后的值。在图A.3中，我们看到当示例将四个指针变量的内容作为整数打印时可能产生的输出。我们还看到了对同一类型的两个指针进行指针减法的效果。

### 图A.2 指针运算示例完成时的内存快照

![](img/e2e5ec857f54673e4aa2136a3f11f564_790_0.png)

### 图A.3 指针运算示例的输出

```
sizeof (planet_t) = 48         sizeof (int) = 4
pl = 2145835092                  nm = 2145835316
p = 2145835140 (pl + 48)         np = 2145835320 (nm + 4)
p - pl = 1
```

## 指向指针的指针

由于C语言使用程序员控制的指针既用于输出和输入/输出参数，也用于访问动态分配的内存（例如链表的节点），有时会出现这种情况：访问动态分配内存的指针变量必须作为输出或输入/输出参数传递给函数。传递指针变量的地址会创建一个指向指针的指针，这个概念需要非常谨慎的编程。

在第13章中，我们使用链表实现了栈数据结构。然而，我们通过将栈的顶指针嵌入到stack_t结构体类型中，向客户端程序隐藏了这一实现细节，如下图A.4所示。

在图A.5中，我们展示了push和pop的一个实现，该实现使用链表但不将其嵌入到stack_t结构体类型中。由于push和pop将栈作为输入/输出参数，这些参数表示为指向stack_node_t类型的指针的指针**。图A.6说明了在main中第四次调用push期间内存的外观，就在push函数代码中的最后一条赋值语句之前。

### 图A.4 链表栈实现的结构体类型

```
typedef char stack_element_t;

typedef struct stack_node_s {
    stack_element_t element;
    struct stack_node_s *restp;
} stack_node_t;

typedef struct {
    stack_node_t *topp;
} stack_t;
```

### 图A.5 使用链表作为栈的push和pop函数

```
/*
 * Creates and manipulates a stack of characters implemented as
 * a linked list of nodes
 */
/* #include <stdio.h>
#include <stdlib> */
/* stack data structure and operations */
typedef char stack_element_t;
typedef struct stack_node_s {
   stack_element_t element;
   struct stack_node_s *restp;
} stack_node_t;

void push(stack_node_t **top_stackpp, stack_element_t c);
stack_element_t pop(stack_node_t **top_stackpp);

int
main(void)
{
   stack_node_t *stackp = NULL;

   /* Builds stack of four characters */
   push(&stackp, '2');
   push(&stackp, '*');
   push(&stackp, 'C');
   push(&stackp, '/'); /* Figure A.6 shows memory */
   push(&stackp, '/'); /* during this call */

   /* Empties stack element by element */
   printf("\nEmptying stack: \n");
   while (stackp != NULL) {
      printf("%c\n", pop(&stackp));
   }

   return (0);
}
```

### 图A.5（续）

```
/*
 * The value in c is placed on top of the stack implemented as
 * a linked list of nodes accessed through top_stackpp
 */
void
push(stack_node_t **top_stackpp, /* input/output - stack     */
     stack_element_t c)          /* input     - element to add */
{
    stack_node_t *newp;          /* pointer to new stack node */

    /* Creates and defines new node */
    newp = (stack_node_t *)malloc(sizeof (stack_node_t));
    newp->element = c;
    newp->restp = *top_stackpp;

    /* Sets stack top pointer to point to new node */
    *top_stackpp = newp;
}
```

```
/* Removes and frees top node of stack, returning character value
 * stored there.
 *
 * Pre:  the stack is not empty
 */
stack_element_t
pop(stack_node_t **top_stackpp)  /* input/output - stack     */
{
    stack_node_t *to_free;       /* pointer to node removed  */
    stack_element_t ans;         /* value at top of stack    */

    to_free = *top_stackpp;      /* saves pointer to node    */
                                 /* being deleted            */
    ans = to_free->element;      /* retrieves value to return*/
    *top_stackpp = to_free->restp; /* deletes top node       */
    free(to_free);               /* deallocates space        */

    return (ans);
}
```

### 图A.6 使用指向指针的指针期间的内存

![](img/e2e5ec857f54673e4aa2136a3f11f564_794_0.png)

## 附录B

### ANSI C标准库

### 按名称字母排序的库功能

| 语法 | 头文件 | 用途 |
|---|---|---|
| `void abort(void);` | `stdlib.h` | 异常终止程序。 |
| `int abs(int x);` | `stdlib.h` | 返回整数的绝对值。 |
| `double acos(double x);` | `math.h` | 返回输入值的反余弦（参数必须在-1到1的范围内）。 |
| `char *asctime (const struct tm *tblock);` | `time.h` | 将存储在`*tblock`中的结构体时间转换为26字符字符串。 |
| `double asin(double x);` | `math.h` | 返回输入值的反正弦（参数必须在-1到1的范围内）。 |
| `void assert(int test);` | `assert.h` | 如果`test`求结果为零，`assert`会在`stderr`上打印一条消息并中止程序。 |
| `double atan(double x);` | `math.h` | 计算输入值的反正切。 |
| `double atan2(double y, double x);` | `math.h` | 计算y/x的反正切。 |
| `int atexit(void (*func)(void));` | `stdlib.h` | 注册一个在正常程序终止时调用的函数。 |
| `double atof(const char *s);` | `math.h` | 将`s`指向的字符串转换为`double`。 |
| `int atoi(const char *s);` | `stdlib.h` | 将`s`指向的字符串转换为`int`。 |
| `long int atol(const char *s);` | `stdlib.h` | 将`s`指向的字符串转换为`long int`。 |
| `void *bsearch(const void *key, const void *base, size_t nelem, size_t width, int (*fcmp)(const void *, const void *));` | `stdlib.h` | 对已排序数组`base`进行二分查找；使用比较例程`*fcmp`返回数组中与搜索键匹配的第一个条目的地址；如果未找到匹配项，则返回0。 |

*本表已获Borland International, Inc.的许可，改编自Borland C++库参考手册。'size_t'是用于内存对象大小和重复计数的类型。

