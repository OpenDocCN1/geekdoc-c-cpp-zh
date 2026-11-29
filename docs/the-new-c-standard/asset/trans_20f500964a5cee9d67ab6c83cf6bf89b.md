

如果 D 出现在函数定义的参数声明列表中，令 B 表示其关联块。

## 注释

```
typedef int T;

void f(T * restrict D /* D is now visible, outside of its associated block. B. */
{
    /* Started D's associated block. B. */
    /* ... */
} /* Ended D's associated block B. */
```

否则，令 B 表示 main 的块（或在独立环境中程序启动时调用的任何函数的块）。

## 注释

此 otherwise 涵盖的情况包括所有具有静态存储期和文件作用域的对象，以及所有具有分配存储期的对象。

在以下内容中，如果在求值 E 之前的 B 的执行过程中的某个序列点上，将 P 修改为指向其先前所指向的数组对象的副本会改变 E 的值，则称指针表达式 E 基于对象 P。

## 注释

这定义了 based 术语。此处使用的 array object 术语是指关于非数组对象的指针表现得像指向包含单个元素的数组的指针的先前规范（尽管从技术上讲，该措辞将自身限制为“仅用于这些运算符的目的”）。

也就是说，E 的值取决于 P 的值，而不是 P 所指向的值。P 的先前值可能是不确定的，因此涉及先前所指向的数组对象的副本是概念性的。

## 示例

```
#include <stdint.h>
#include <stdint.h>
#include <string.h>

struct t
{
    int sq;
    int i;
} a[2] = { 0, /* ... */ };

void WG14_N448(struct t *restrict P,
{
    Bool c_flag        /* Block B, associated with P, has started here. */
    struct t q;
    intptr_t n;
    /*
    Adjust P to point at copy of original object?
    if (c_flag)
    {
    struct t *r;
    r = malloc(2*sizeof(*P));
```

```
memcpy(r, P, 2*sizeof(*P));
P = r;
}
q = P;
n = (intptr_t)P;
/* Lists of pointer expressions that are, and are not,
based on object P, in the execution of block B.
*/

| expression E | expression E |
| --- | --- |
| based on object P | not based on object P |
| P | P->q |
| P+1 | P[1].q |
| &P[1] | && |
| &P[1].i | && |
| q | q->q |
| (char *)P | ((char *)(P->i) |
| (struct t *)n | ((struct t *)n)->q */

/* Block B has ended here. */
}
void f(void)
{
WG14_N448(a, 0);
WG14_N448(a, 1);
}
```

1507 注意，'based' 仅针对具有指针类型的表达式定义。

## 注释

例如，在前一句 C 子句的示例子句中给出的示例函数 WG14_N448 中，q->q 定义了 based，但 q->i 未定义。

1508 在 B 的每次执行期间，令 L 为任何其 &L 基于 P 的左值。

## 注释

这定义了术语 L。从基于 P 的 L 的地址开始，我们可以使用它沿任何指针链回溯。

## 示例

在以下内容中，(&p->v[i])（等同于 (p->v)+i）基于受限指针 p->v。沿指针链向上，&(&p->v) 基于受限指针 p。

```
typedef struct {
    int n;
    double * restrict v;
} vector;
void f(vector * restrict p)
{
p->v[i];
}
```

如果 L 用于访问其所指定对象 X 的值，并且 X 也被修改（通过任何方式），则适用以下要求：T 不得具有 const 限定。

## 注释

此要求意味着，如果 T 具有 const 限定，则该限定不能被去除，且不能通过某个非 const 限定的值 L 修改对象 X（如果发生此操作序列，行为将是未定义的）。

## 示例

在 WG14_N866_F 的定义中使用 const（通过 typedef 名称 T）和 restrict 意味着 g 仅访问 *p 的值，而不修改它。在某些处理器架构上，翻译器可以使用此信息生成代码，在调用 g 之前启动从 *p 的加载，从而在 g 的执行过程中和返回语句中都更早地使该值可用。性能收益的大小将取决于类型 T 的大小。

```
typedef const int T; /* Some type T. */
extern void g();

T WG14_N866_F(T * restrict p)
{
    g(p);
    return *p;
}
```

用于访问 X 值的其他每个左值也应具有基于 P 的地址。

## 注释

在程序翻译期间自动推断用于访问 X 的左值集在计算上可能非常昂贵。能够假设这些左值基于 P（否则行为未定义）可显著降低优化器的计算开销（在执行依赖于点到信息的优化时）。

出于本子句的目的，修改 X 的每次访问都应被视为也修改 P。

## 注释

标准的措辞可以通过多种方式促进优化。可能性包括：(1) 对常见情况的行为进行界定（例如，限制受限指针引用的对象的访问方式），以及 (2) 确保边缘情况具有未定义行为（翻译器无需费心考虑它们，行为可以是任意发生的情况）。本 C 句子的目的是使一些尴尬的边缘情况成为未定义行为。

## 示例

当函数定义的一个或多个参数具有受限指针类型时，翻译器需要能够优化函数体，而与实际传递的参数无关。在函数调用中，将对象的地址作为两个单独参数的值传递的情况相当常见。以下示例基于 Homer 撰写的文档 WG14/N866 中的讨论。

```
typedef struct {
    int n;
    double * restrict v;
} vector;
void WG14_N866_C(vector * restrict p, vector * restrict q)
```

```
{
 int i;
 for(i=1; i < p->n; i++)
   p->v[i] += q->v[i-1];
}
```

此 C 子句对调用 WG14_N866_C(&x, &y) 和 WG14_N866_C(&x, &x)（当 x.n==1 时）给出什么行为？

- 1. B 是 WG14_N866_C 定义的函数体所形成的块，
- 2. 令 L 为左值 p->v[i]，X 为其所指定的对象，
- 3. &(p->v[i])（等同于 (p->v)+i）基于受限指针 p->v，
- 4. 对 X 的修改也被视为修改 p->v 所指定的对象（当前 C 句子），
- 5. 递归地，&(p->v) 基于受限指针 p，
- 6. 当传递的参数为 (&x, &y) 时，p 和 q 引用不同的对象，且没有其他指针基于 p，
- 7. 当参数为 (&x, &x) 时，同一对象也通过左值 q->v 被访问，但 &(q->v) 不基于 p，因此行为未定义。

因此，翻译器能够无条件地优化函数 WG14_N866_C 的主体（要么 restrict 语义确实成立，要么未定义行为可以是它不成立 :-)。

在以下函数定义中，即使 #a 和 #b 碰巧引用同一对象，成员 a->p 和 b->q 也将是不同的受限指针。翻译器可以推断 *(a->p) 和 *(b->q) 是不同的对象，因此没有潜在的别名来阻碍对 f 函数体的优化。

```
typedef struct {
 int * restrict p;
 int * restrict q;
} T;

int WG14_N866_E(T * restrict a, T * restrict b)
{
 (*a->p) += 1;
 return (*b->q);
}
```

在 WG14_N866_E 的执行期间，实际被修改的唯一对象是 (*a)->p。现在 &((*a)->p) 是 a->p，一个受限指针，因此 a->p 也被视为被修改。递归地，&((a->p)) 基于 a，另一个受限指针。因为没有其他左值用于访问 (*a)->p 或 a->p，所以规范的所有要求都已满足（并且它们不涉及 b）。

1512 如果 P 被赋予基于另一个受限指针对象 P2（与块 B2 关联）的指针表达式 E 的值，那么 B2 的执行应在 B 的执行之前开始，或者 B 的执行应在赋值之前结束。

## 注释

此要求允许将受限指针作为参数传递给函数调用，并允许在嵌套作用域中的受限指针被赋予来自外部作用域的受限指针的值。如果受限指针的值被赋予嵌套作用域中的另一个受限指针（例如 P_nest），则该要求仅适用于 P_nest 的作用域内，并且仅适用于在该作用域内被修改且通过基于 P_nest 的表达式至少被引用一次的对象。

B2 的执行在赋值之前结束的情况涵盖了从函数调用返回的基于受限指针对象 P2 的值被赋予 P 的情况。

