

struct node *pop(struct node *p, int *value) {
    struct node *temp;
    if (p == NULL) {
        printf(" The stack is empty can not pop Error\n");
        exit(0);
    }
    *value = p->data;
    temp = p;
    p = p->link;
    free(temp);
    return(p);
}

void main() {
    struct node *top = NULL;
    int n, value;
    do {
        do {
            printf("Enter the element to be pushed\n");
            scanf("%d", &value);
            top = push(top, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to pop an element\n");
        scanf("%d", &n);
        while (n == 1) {
            top = pop(top, &value);
            printf("The value popped is %d\n", value);
            printf("Enter 1 to pop an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}

## 14.4.3 栈的应用

栈的一个应用是表达式求值。像 a = b + c*d/ e–f 这样的复杂赋值语句可能有多种不同的解释。因此，为了赋予唯一含义，使用了优先级和结合性规则。但是，以当前形式（称为中缀表示法）由计算机求值表达式仍然很困难。在中缀表示法中，二元运算符位于操作数之间。一元运算符位于操作数之前。为了对其求值，首先将其转换为后缀形式，其中运算符位于操作数之后。例如，表达式 a*(b–c)/d 的后缀形式是 abc-*d/。后缀表达式的好处在于，它们不需要任何优先级规则或括号来进行唯一定义。因此，可以使用基于栈的算法对后缀表达式进行求值。

## 程序 14.4：将中缀表达式转换为前缀形式的程序

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#define N 80
typedef enum {FALSE, TRUE} bool;
#include "stack.h"
#include "queue.h"
#define NOPS 7

char operators[] = "()/^*+-";
int priorities[] = {4, 4, 3, 2, 2, 1, 1};
char associates[] = " RLLLL";

char t[N]; char *tptr = t; // this is where prefix will be saved.
int getIndex(char op) {
    /*
    *returns index of op in operators.
    */
    int i;
    for (i = 0; i < NOPS; ++i)
        if (operators[i] == op)
            return i;
    return -1;
}
int getPriority(char op) {
    /*
    *returns priority of op.
    */
    return priorities[getIndex(op)];
}

char getAssociativity(char op) {
    /*
    *returns associativity of op.
    */
    return associates[getIndex(op)];
}
void processOp(char op, queue *q, stack *s) {
    /*
    *performs processing of op.
    */
    switch (op) {
    case ')':
        printf("\tS pushing )...\n");
        sPush(s, op);
        break;
    case '(':
        while (!qEmpty(q)) {
            *tptr++ = qPop(q);
            printf("\tQ popping %c...\n", *(tptr - 1));
        }
        while (!sEmpty(s)) {
            char popop = sPop(s);
            printf("\tS popping %c...\n", popop);
            if (popop == ')')
                break;
            *tptr++ = popop;
        }
        break;
    default: {
        int priop; // priority of op.
        char topop; // operator on stack top.
        int pritop; // priority of topop.
        char assstop; // associativity of topop.
        while (!sEmpty(s)) {
            priop = getPriority(op);
            topop = sTop(s);
            pritop = getPriority(topop);
            assstop = getAssociativity(topop);
            if ((pritop < priop) || (pritop == priop && assstop == 'L') || (topop == ')'))
                break;
            while (!qEmpty(q)) {
                *tptr++ = qPop(q);
                printf("\tQ popping %c...\n", *(tptr - 1));
            }
            *tptr++ = sPop(s);
            printf("\tS popping %c...\n", *(tptr - 1));
        }
        printf("\tS pushing %c...\n", op);
        sPush(s, op);
        break;
    }
    }
}
bool isop(char op) {
    /* is op an operator? */
    return (getIndex(op) != -1);
}
char *in2pre(char *str) /* returns valid infix expr in str to prefix. */
{
    char *sptr;
    queue q = {NULL};
    stack s = NULL;
    char *res = (char *)malloc(N * sizeof(char));
    char *resptr = res;
    tptr = t;
    for (sptr = str + strlen(str) - 1; sptr != str - 1; sptr--) {
        printf("processing %c tptr-t=%d...\n", *sptr, tptr - t);
        if (isalpha(*sptr)) // if operand.
            qPush(&q, *sptr);
        else if (isop(*sptr)) // if valid operator.
            processOp(*sptr, &q, &s);
        else if (isspace(*sptr)) // if whitespace.
            ;
        else {
            fprintf(stderr, "ERROR:invalid char %c.\n", *sptr);
            return "";
        }
    }
    while (!qEmpty(&q)) {
        *tptr++ = qPop(&q);
        printf("\tQ popping %c...\n", *(tptr - 1));
    }
    while (!sEmpty(&s)) {
        *tptr++ = sPop(&s);
        printf("\tS popping %c...\n", *(tptr - 1));
    }
    *tptr = 0;
    printf("t=%s.\n", t);
    for (tptr--; tptr != t - 1; tptr--) {
        *resptr++ = *tptr;
    }
    *resptr = 0;
    return res;
}
int main() {
    char s[N];

    puts("enter infix freespaces max 80. ");
    gets(s);
    while (*s) {
        puts(in2pre(s));
        gets(s);
    }

    return 0;
}
```

## 说明

1. 在中缀表达式中，二元运算符分隔其操作数（一元运算符位于其操作数之前）。在后缀表达式中，运算符的操作数位于运算符之前。在前缀表达式中，运算符位于其操作数之前。与后缀类似，前缀表达式也是无括号的，也就是说，任何中缀表达式都可以无歧义地写成其前缀等价形式，而不需要括号。

2. 要将中缀表达式转换为逆前缀，需从右到左扫描。维护一个操作数队列，需注意中缀和前缀中操作数的顺序保持不变。因此，在扫描中缀表达式时，每当遇到操作数，就将其入队。如果扫描的元素是右括号（')'），则将其压入运算符栈。如果扫描的元素是左括号（'('），则将操作数队列清空到前缀输出，接着弹出运算符栈中直到（但不包括）右括号的所有运算符。

3. 如果扫描的元素是任意运算符 o，则检查运算符栈中优先级高于 o 的运算符。这些运算符在清空操作数队列后被弹出并写入前缀输出。最后，运算符 o 被压入栈中。

4. 当中缀表达式扫描完成后，首先清空操作数队列，然后清空运算符栈到前缀输出。中缀输入中的任何空白字符都被忽略。因此，可以反转前缀输出以获得中缀输入所需的前缀表达式。

## 示例

如果中缀表达式是 a*b + c/d，则从右到左扫描表达式时算法的不同快照如表 14.1 所示。

| 步骤 | 表达式元素 | 剩余操作数 | 已扫描运算符队列 | 前缀输出栈 |
|------|-----------|-----------|----------------|-----------|
| 0 | a*b+c/d | 无 | 空 | 空 |
| 1 | a*b+c/d | d | 空 | 无 |
| 2 | a*b+ c / d | / | 空 | |
| 3 | a*b+ c d | c | / | 无 |
| 4 | a*b + | + | dc/ | |
| 5 | a* b | + | dc/ | |
| 6 | A * b | +dc/ | | |
| 7 | 无 | A b | a *+dc/ | |
| 8 | 无 | 无 | 空 | dc/ba*+ |

得到的最终前缀输出是 dc/ba*+，其逆序为 +*ab/cd，即输入中缀表达式 a*b + c/d 的前缀等价形式。请注意，在步骤 1、3、5 和 7 中，所有操作数都只是被推入队列。在步骤 2 中，运算符 / 被推入空的运算符栈。

在步骤 4 中，运算符 + 与栈中的元素进行比较。由于 /（除法）的优先级高于 +（加法），队列被清空到前缀输出（因此得到输出 ‘dc’），然后写入运算符 /（因此得到输出 ‘dc/’）。接着将运算符 + 压入栈。在步骤 6 中，运算符 * 与栈元素进行比较。由于 *（乘法）的优先级高于 +（加法），* 被压入栈。步骤 8 表示中缀表达式已全部扫描。因此，操作数队列被清空到前缀输出（得到 ‘dc/ba’），接着清空运算符栈（得到 ‘dc/ba*+’）。

## 要点

- 1. 前缀表达式是无括号的。
- 2. 要将中缀表达式转换为前缀等价形式，需从右到左扫描。得到的前缀表达式是所需前缀等价形式的逆序。
- 3. 中缀到前缀的转换需要一个操作数队列和一个栈，这与中缀到后缀的转换类似。
- 4. 前缀表达式中操作数的顺序与其中缀等价形式相同。
- 5. 如果扫描的运算符 o1 与栈顶运算符 o2 优先级相同，则检查 o2 的结合性。如果 o2 是右结合的，则将其从栈中弹出。

## 自我评估问题：

- 3. 栈也被称为 ______ 数据结构。

