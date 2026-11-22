

## 图 6.15（续）

```
80. /*
81. char
82. get_operator(void)
83. {
84. 	char op;
85. 
86. 	printf("Enter an arithmetic operator (+,-,*, or /)\n");
87. 	for (scanf("%c", &op);
88. 		op != '+' && op != '-' &&
89. 		op != '*' && op != '/';
90. 		scanf("%c", &op)) {
91. 		if (op != '\n')
92. 			printf("%c invalid, reenter operator (+,-,*, /)\n ", op);
93. 	}
94. 	return (op);
95. }
96. 
97. /*
98.  * Adds fractions represented by pairs of integers.
99.  * Pre: n1, d1, n2, d2 are defined;
100.  *      n_ansp and d_ansp are addresses of type int variables.
101.  * Post: sum of n1/d1 and n2/d2 is stored in variables pointed
102.  *       to by n_ansp and d_ansp. Result is not reduced.
103.  */
104. void
105. add_fractions(int   n1, int   d1, /* input - first fraction */
106. 		   int   n2, int   d2, /* input - second fraction */
107. 		   int *n_ansp, int *d_ansp) /* output - sum of 2 fractions*/
108. {
109. 	int denom,    /* common denominator used for sum (may not be least) */
110. 	    numerator, /* numerator of sum */
111. 	    sign_factor; /* -1 for a negative, 1 otherwise */
112. 
113. 	/* Finds a common denominator */
114. 	denom = d1 * d2;
115. 
116. 	/* Computes numerator */
117. 	numerator = n1 * d2 + n2 * d1;
118. 
119. 	/* Adjusts sign (at most, numerator should be negative) */
if (numerator * denom >= 0)
    sign_factor = 1;
else
    sign_factor = -1;

numerator = sign_factor * abs(numerator);
denom = abs(denom);

/* Returns result */
*n_ansp = numerator;
*d_ansp = denom;
}

/*
****** STUB ******
* Multiplies fractions represented by pairs of integers.
* Pre: n1, d1, n2, d2 are defined;
* n_ansp and d_ansp are addresses of type int variables.
* Post: product of n1/d1 and n2/d2 is stored in variables pointed
to by n_ansp and d_ansp. Result is not reduced.
*/
void
multiply_fractions(int n1, int d1, /* input - first fraction */
    int n2, int d2, /* input - second fraction */
    int *n_ansp, /* output */
    int *d_ansp) /* product of 2 fractions */
{
/* displays trace message */
printf("\nEntering multiply_fractions with\n");
printf("n1 = %d, d1 = %d, n2 = %d, d2 = %d\n", n1, d1, n2, d2);
/* Defines output arguments */
*n_ansp = 1;
*d_ansp = 1;
}

/*
****** STUB ******
* Finds greatest common divisor of two integers
*/
int
160. find_gcd (int n1, int n2) /* input - two integers */
{
    int gcd;

    /* Displays trace message */
    printf("\nEntering find_gcd with n1 = %d, n2 = %d\n", n1, n2);

    /* Asks user for gcd */
    printf("gcd of %d and %d? > ", n1, n2);
    scanf("%d", &gcd);

    /* Displays exit trace message */
    printf("find_gcd returning %d\n", gcd);
    return (gcd);
}

/*
* Reduces a fraction by dividing its numerator and denominator by their
* greatest common divisor.
*/
void
reduce_fraction(int *num, /* input/output - */
    int *denom) /* numerator and denominator of fraction */
{
    int gcd; /* greatest common divisor of numerator & denominator */

    gcd = find_gcd(*num, *denom);
    *num = *num / gcd;
    *denom = *denom / gcd;
}

/*
* Displays pair of integers as a fraction.
*/
void
print_fraction(int num, int denom) /* input - numerator & denominator */
{
    printf("%d/%d", num, denom);
}
```

## 测试

我们选择让你编写分数系统的部分内容，但我们仍希望测试已完成的函数。我们为每个尚未完成的函数插入了一个桩。每个桩都会打印一条标识消息并为其输出参数赋值。为便于测试，我们使 `find_gcd` 桩具有交互性，以便程序测试人员可以输入正确的最大公约数，并查看这是否会导致正确的结果。

## 图 6.16 包含桩的部分完整程序的示例运行

```
Enter a common fraction as two integers separated by a slash> 3/-4
Invalid-denominator must be positive
Enter a common fraction as two integers separated by a slash> 3/4
Enter an arithmetic operator (+,-,*,/, or /)
> +
Enter a common fraction as two integers separated by a slash> 5/8
Entering find_gcd with n1 = 44, n2 = 32
gcd of 44 and 32? > 4
find_gcd returning 4

3/4 + 5/8 = 11/8
Do another problem? (y/n)> y
Enter a common fraction as two integers separated by a slash> 1/2
Enter an arithmetic operator (+,-,*,/, or /)
> 5
5 invalid, reenter operator (+,-,*,/, or /)
> *
Enter a common fraction as two integers separated by a slash> 5/7
Entering multiply_fractions with
n1 = 1, d1 = 2, n2 = 5, d2 = 7
Entering find_gcd with n1 = 1, n2 = 1
gcd of 1 and 1? > 1
find_gcd returning 1

1/2 * 5/7 = 1/1
Do another problem? (y/n)> n
```

## 6.6 节练习

### 自查

- 1. 为什么 `scan_fraction` 的参数使用指针类型？

- 2. 为什么调用 `add_fractions` 和 `multiply_fractions` 的 switch 语句中不需要包含 default 分支？

### 编程

- 1. 将以下算法实现为图 6.15 中常用分数系统所需的 `find_gcd` 函数。你的函数将找到整数 `n1` 和 `n2` 的最大公约数（即所有公因数的乘积）。
  - 1. 将 `n1` 的绝对值放入 `q`，将 `n2` 的绝对值放入 `p`。
  - 2. 将 `q` 除以 `p` 的余数存入 `r`。
  - 3. 当 `r` 不为零时
    - 4. 将 `p` 复制到 `q`，将 `r` 复制到 `p`。
    - 5. 将 `q` 除以 `p` 的余数存入 `r`。
  - 6. `p` 即为最大公约数。

- 2. 编写函数 `multiply_fractions`。如果结果的分母为零，则显示错误消息并将分母更改为 1。

## 6.7 调试和测试程序系统

我们已经看到，测试是在受控条件下运行程序或程序的一部分，并验证结果是否符合预期的过程。测试的目的是在删除所有语法错误并成功编译程序后，检测程序缺陷。测试越彻底，发现缺陷的可能性就越大。然而，无论测试多少次，都无法保证足够复杂的程序中没有缺陷。测试每个函数可能执行的所有可能输入和状态所需的测试用例数量，可能会迅速变得巨大到无法承受。这就是商业软件产品有连续版本或用户必须安装的补丁的原因之一。版本 n 通常会修正在版本 n - 1 中发现的错误。

测试通常在以下级别进行：

- **单元测试**是指测试软件中最小的可测试单元，即单个函数。要执行单元测试，我们会编写一个简短的驱动函数来调用被测试的函数。驱动函数首先为所有输入和输入/输出参数赋值。接下来是对被测试函数的调用。调用函数后，驱动程序应显示函数结果。图 6.17 显示了用于对函数 `scan_fraction` 进行单元测试的驱动程序。

## 图 6.17 函数 scan_fraction 的驱动程序

```
/* Driver for scan_fraction */
int
main(void)
{
   int num, denom;
   printf("To quit, enter a fraction with a zero numerator\n");
   scanf_fraction(&num, &denom);
   while (num != 0) {
      printf("Fraction is %d/%d\n", num, denom);
      scanf_fraction(&num, &denom);
   }
   return (0);
}
```

集成测试涉及测试函数之间的交互。在大型系统中，测试依赖于其他函数（这些函数的单元测试可能尚未完成）的函数，需要能够让临时函数替代仍在测试中的函数。尚未实现或单元测试的函数的替代品称为桩。图 6.18 中所示的函数 `multiply_fractions` 这样的桩，与其替换的函数具有相同的头部，但其主体仅显示一条指示桩已被调用的消息，并为任何输出参数或返回数据提供临时值。

系统测试是在程序将要使用的上下文中对整个程序进行测试。程序通常是称为系统的其他程序和硬件集合的一部分。有时，程序在加载其他软件之前会正常工作，但加载后会出现无明显原因的故障。

验收测试是旨在证明程序满足其功能需求的系统测试。它通常涉及在真实环境或真实环境的近似环境中使用系统。

### 程序系统测试提示

以下是消除程序系统缺陷的建议列表。

- 1. 编写代码时，使用注释仔细记录每个函数参数和局部变量。同时，使用注释描述函数的目的。

- 2. 进入函数时显示函数名，以创建执行跟踪。

