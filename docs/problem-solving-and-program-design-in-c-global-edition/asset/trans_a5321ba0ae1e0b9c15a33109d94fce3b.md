

### 图 6.18 函数 multiply_fractions 的存根

```c
/**
***** STUB *****
*
* Multiplies fractions represented by pairs of integers.
* Pre: n1, d1, n2, d2 are defined;
* n_ansp and d_ansp are addresses of type int variables.
* Post: product of n1/d1 and n2/d2 is stored in variables pointed
* to by n_ansp and d_ansp. Result is not reduced.
*/
void
multiply_fractions(int n1, int d1, /* input - first fraction */
int n2, int d2, /* input - second fraction */
int *n_ansp, /* output -
int *d_ansp) /* product of 2 fractions */
{
/* Displays trace message */
printf("\nEntering multiply_fractions with\n");
printf("n1 = %d, d1 = %d, n2 = %d, d2 = %d\n", n1, d1, n2, d2);
/* Defines output arguments */
*n_ansp = 1;
*d_ansp = 1;
}
```

- 3. 在进入函数时跟踪或显示所有输入和输入/输出参数的值。检查这些值是否合理。

- 4. 从函数返回后跟踪或显示所有函数输出的值。通过手工计算验证这些值是否正确。确保将所有输入/输出和输出参数声明为指针类型。

- 5. 确保函数存根为每个输出参数所指向的变量赋值，并且如果函数类型不是 void，则返回一个值。

如果你使用调试器，你可能能够指定是希望将函数视为单条语句来执行，还是希望逐条执行函数中的各个语句。最初，将函数作为单条语句执行并跟踪所有输入和输出参数的值（上述提示 3 和 4）。如果函数结果不正确，则逐条执行其各个语句。

如果你不使用调试器，应该在编写每个函数时就规划调试工作，而不是等到整个程序完成后再进行。在函数的原始 C 代码中包含显示语句（调试提示 2 至 4 中提到的）。当你确信函数工作正确后，删除调试语句。一种简单的方法是将它们括在符号 /* 和 */ 内，将其改为注释；如果以后出现问题，可以删除这些符号，从而将注释改回可执行语句。

## 6.8 常见编程错误

使用带参数列表的函数时，错误的机会很多，因此必须格外小心。对新程序员来说，正确使用参数很难掌握，但这是一项基本技能。一个明显的陷阱是不确保实际参数列表的项目数与形式参数列表相同。每个实际输入参数必须是可以赋给其对应形式参数的类型。实际输出参数必须与对应的形式参数具有相同的指针数据类型。

在产生多个结果的函数中很容易引入错误。如果输出参数不是指针类型，或者调用函数未发送正确的变量地址，则函数结果将不正确。

C 的作用域规则决定了名称在何处可见并因此可以被引用。如果在其作用域之外引用标识符，将导致 `undeclared symbol` 语法错误。

## 章节复习

- 1. 程序可以声明指向指定类型变量的指针。例如，`int *mp` 将 `mp` 声明为指向整数的指针。语句 `mp = &p;` 将 `p`（类型 `int`）的地址存储在 `mp` 中。一元间接运算符 `*` 允许通过指针进行间接访问。语句 `n1 = *mp;` 将 `p` 的值存储在 `n1` 中，其中 `*mp` 表示跟随 `mp` 中的指针。语句 `*mp = n2;` 将 `n2`（类型 `int`）的值存储在变量 `p` 中。

- 2. 声明 `FILE *inPtr;` 将 `inPtr` 声明为指向 `FILE` 变量的指针。函数 `fopen` 用于准备文件以供 C 程序访问。函数 `fscanf`（`printf`）用从文件读取（向文件写入）数据。函数 `fclose` 用于关闭或断开文件。

- 3. 参数使程序员能够将数据传递给函数，并从函数返回多个结果。参数列表在函数及其调用程序之间提供了一条高度可见的通信路径。使用参数使函数每次执行时都能处理不同的数据，从而更容易在其他程序中重用该函数。

- 4. 参数可用于向函数输入、输出或返回结果，以及同时用于输入和输出。输入参数仅用于将数据传递给函数。参数的声明类型与数据的类型相同。输出和输入/输出参数必须能够访问调用函数数据区中的变量，因此它们被声明为指向结果数据类型的指针。对应于输入参数的实际参数可以是表达式或常量；对应于输出或输入/输出参数的实际参数必须是变量的地址。

- 5. 函数可以使用声明为指针的参数来返回值。在函数调用中使用 &x 将 x 的地址传递给输出参数或输入/输出参数。在被调用的函数中，使用 *xp = ... 为与形式参数 xp 关联的实际参数赋值。

- 6. 标识符的作用域决定了其可以在何处被引用。参数或局部变量可以在声明它的函数的任何位置引用。函数名从其声明（函数原型）到源文件末尾均可见，但不包括具有同名局部变量的函数内部。常量宏也适用相同规则：它从其 #define 指令处可见。

## 新的 C 结构

| 结构 | 作用 |
| :--- | :--- |
| 文件打开 | |
| `inp = fopen("num.txt", "r");`<br>`output = fopen("out.txt", "w");` | 将 num.txt 打开为输入文件，将文件指针存储在 inp 中。将 out.txt 打开为输出文件，将文件指针存储在 output 中。 |
| 输入/输出函数调用 | |
| `fscanf(inp, "%d%d", &mid, &low);` | 将文件 num.txt 中的输入数据复制到类型 int 的变量 mid 和 low 中。 |
| `fprintf(out, "$%d %d %d\n", high, mid, low);` | 在文件 out.txt 中存储一行，包含 high、mid 和 low 的值。 |
| 文件关闭 | |
| `fclose(inp);`<br>`fclose(output);` | 关闭输入文件 num.txt 和新创建的文件 out.txt。 |
| 返回多个结果的函数 | |
| `void make_change(double change, double token_val, int *num_tokenp, double *leftp)`<br>`/* input */`<br>`/* input */`<br>`/* output*/`<br>`/* output*/`<br>`{`<br>`*num_tokenp = floor(change / token_val);`<br>`*leftp = change - *num_tokenp * token_val;`<br>`}` | 确定找零金额中应包含多少张某种面值的钞票或硬币（token_val）。该数字通过输出参数 num_tokenp 返回。剩余待找零的金额通过输出参数 leftp 返回。以下调用将 3 赋给 num_twenties，将 11.50 赋给 remaining_change。int num_twenties; double remaining_change; ... make_change(71.50, 20.00, &num_twenties, &remaining_change); |
| 带输入/输出参数的函数 | |
| `void correct_fraction(int *num, /* input */`<br>`int *denom) /* output */`<br>`{`<br>`if ((*num * *denom) > 0)`<br>`*num = abs(*num);`<br>`else`<br>`*num = -abs(*num);`<br>`*denom = abs(*denom);`<br>`}` | 以下调用将普通分数的形式更正，使分母始终为正（例如，-5/3 而非 5/-3）。<br>`int num, denom;`<br>`num = 5;`<br>`denom = -3;`<br>`correct_fraction(&num, &denom);` |

## 快速检查练习

- 1. 函数调用中传递的项目是 ______。相应的 ______ 出现在函数原型和函数头中。

- 2. 常量和表达式可以作为对应于 ______ 参数的形式参数的实际参数。

- 3. 当程序不再需要其输入和输出文件时，通过调用 ______ 来关闭它们。

- 4. 哪个测试级别用于测试最小的软件片段？

- 5. 以下哪项用于测试部分完整系统中的程序流程：驱动程序还是存根？

- 6. 程序中可以引用标识符的部分称为标识符的 ______。

- 7. 在以下程序中标记为 /* values here */ 的点处，main 函数变量 a 和 b 的值是多少？

```
/* experimental */
void trail(float a);
int main(void)
{
    float a, b;
    a = 1.8; b = 2.1;
    trail(a);
    trail(b); /* values here */
    ...
}
```

