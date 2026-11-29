

```c
integral = (long)x;
fractional = (x - integral + 1) * DIGITS;
if (!integral)
    str[i++] = '0';
while (integral)
{
    k = k * 10 + integral % 10;
    integral = integral / 10;
}
integral = k;
k = 0;
while (fractional > 1)
{
    k = k * 10 + fractional % 10;
    fractional = fractional / 10;
}
fractional = k;
while (integral > 1)
{
    str[i++] = integral % 10 + 48;
    integral = integral / 10;
}
str[i++] = '.';
if (!fractional)
    str[i++] = '0';
while (fractional)
{
    str[i++] = fractional % 10 + 48;
    fractional = fractional / 10;
}
str[i] = 0;
}
```

### Explanation

在上述程序中，函数 float string 接受两个参数，一个是浮点数，另一个是字符数组。它将浮点数转换为字符串并将其存储在字符数组中。

浮点类型值分为两部分

- (i) 整数部分
- (ii) 小数部分

每个部分都转换为字符串，并用 "." 分隔依次存储在字符数组中。首先我们检查值是否为负数。如果值为负数，则将其转换为正数，并在字符数组的第 1 个位置放置 '-' 字符。

## P. 28. 用不同的方式编写一个函数，使其返回 f(7) = 4 或 f(4) = 7。

### Solution

```c
main()
{
    int n;
    n = show(7);
    printf("%d\n", n);
    n = show(4);
    printf("%d\n", n);
}
int show(int x)
{
    return x ^ 3;
}
```

### Explanation

该程序基本上要求一个解决方案：如果参数是 7 则产生 4，反之亦然，即如果参数是 4 则产生 7。在解决方案中，我们有一个以这种方式定义的函数：如果传入 4 则返回 7，如果传入 7 则返回 4。其背后的概念是：当我们将 7 与 3 进行 XOR 运算时，结果是 4；同样，将 4 与 3 进行 XOR 运算可得到 7。因此，函数将通过与传入的数字进行 XOR 运算来返回值。此程序仅适用于 7 和 4 的值。

## P. 29. 编写一个程序，检查给定的无符号数是否是 3 的倍数，且不得使用除法或取模运算符。

### Solution

```c
main()
{
    unsigned int number;
    int ret;
    printf("Enter a Number");
    scanf("%d", &number);
    ret = check(number);
    if (ret == 1)
        printf("%d is a Multiple of 3", number);
    else
        printf("%d is not a Multiple of 3", number);
}
int check(unsigned int number)
{
    while (number > 3)
        number -= 3;
    return (number == 3) ? 1 : 0;
}
```

### Explanation

该解决方案背后的逻辑是：如果我们想判断某个数是否能被 3 整除，则只要该数大于 3，就不断从该数中减去 3。如果最后的值小于 3，则原数不能被 3 整除。如果等于 3，则该数能被 3 整除。在此过程中，我们只使用减法（–）运算符，而不使用除法或取模运算符。同样的逻辑可用于判断任何数是否能被任何其他数整除。

## P. 30. 编写一个程序，从给定数字的各位数字中组成最大的数。例如，对于 374，结果是 743。

### Solution

```c
main()
{
    long int number, copy;
    int arr[8], x, y, digit, j = 0;
    printf("Enter a Number\n");
    scanf("%ld", &number);
    copy = number;
    x = 0;
    while (copy)
    {
        digit = copy % 10;
        if (x == 0)
            arr[x] = digit;
        else
        {
            for (j = x - 1; j >= 0 && digit > arr[j]; j--)
                arr[j + 1] = arr[j];
        }
        arr[j + 1] = digit;
        x++;
        copy /= 10;
    }
    number = 0;
    for (j = 0; j < x; j++)
        number = number * 10 + arr[j];
    printf("The Required number is %ld", number);
}
```

### Explanation

在这里，我们将每个数字按升序存储在数组中，然后通过第二个循环计算出数字。

## P. 31. 编写一个程序，在不使用任何条件的情况下对数组进行排序。

### Solution

```c
main()
{
    int a[] = {21, 13, 5, 9, 8};
    int size = 5;
    int i, j, temp;
    int avg, meandiff, eval;
    for (i = 0; size - i; i++)
    {
        for (j = 1; size - j; j++)
        {
            avg = a[j] + a[i];
            meandiff = a[j] - a[i];
            eval = 2 * a[j] - abs(meandiff) - avg;
            if (eval)
            {
                temp = a[i];
                a[i] = a[j];
                a[j] = temp;
            }
        }
    }
    for (i = 0; size - i; i++)
    {
        printf("%d\t", a[i]);
    }
}
```

### Explanation

在这里，我们使用插入排序交换了数组，但在检查条件时采用了一种略有不同的方法。也就是说，要检查 i <= size，我们使用 size - i，这样如果 i 的值等于 size，则它们的差为零，这意味着条件为假。同样，要检查 a[i] > a[j]，我们使用三条语句。也就是说，我们先求出两者的和 avg，然后计算差值 meandiff，再通过从 2 乘以 a[j] 中减去 avg 和 meandiff 的绝对值来计算 eval，然后将条件值存储在 eval 中。

## P. 32. 如何返回数组中两个相邻整数的最大和？

### Solution

```c
main()
{
    int array[10] = {10, 20, 30, 11, 16, 1, -90, 0, 89, 3};
    int x, m = 0, s = 0, val1 = array[0], val2 = array[1];
    for (x = 0; x < 9; x++)
    {
        if (s < (array[x] + array[x + 1]))
        {
            val1 = array[x];
            val2 = array[x + 1];
            s = array[x] + array[x + 1];
        }
    }
    printf("The Sum is of the member %d and %d is largest and sum is %d", val1, val2, s);
}
```

### Explanation

在这里，数组中包含一些随机顺序的数字。我们需要找出数组中两个连续数字的和。这可以通过一个循环来实现，该循环从数组的第一个元素扫描到倒数第二个元素。在每次迭代中，将数组的第 x 个元素和第 x + 1 个元素相加，并将结果与变量 s 进行比较，如果 s 较小，则用结果更新 s 的值。

## P. 33. 编写高效代码，从数组的有序列表中提取唯一元素。

### Solution

```c
void find_unique(int array[], int length)
{
    int i, count = 1;
    for (i = 0; i < length - 1; i++)
    {
        if (array[i] != array[i + 1] && count == 1)
        {
            printf("%d", array[i]);
        }
        else
            count++;
        if (array[i] && count > 1)
        {
            count = 1;
            if (i == length - 2)
                printf("%d", array[i + 1]);
        }
    }
}

main()
{
    int a[10] = {0, 0, 2, 2, 3, 4, 5, 6, 8, 8};
    int length = sizeof(a) / sizeof(a[0]);
    find_unique(a, length);
}
```

### Explanation

该解决方案背后的秘诀是找出在有序数组中识别唯一元素的高效方法。逻辑表明，如果数组是有序的，那么所有与下一个元素内容不匹配的元素都是唯一的。如果它们不是唯一的，那么下一个元素必须与当前元素具有相同的内容。为了实现这一点，我们使用了一个名为 find_unique 的函数，它接受两个参数：一个是数组，另一个是数组的长度。循环将继续 n 次，其中 count 统计每个字符的频率。如果 count 等于 1 且值不等于下一个元素，则找到了唯一元素，否则 count 加 1。

## P. 34. 编写一个 C 程序，反转给定字符串中的单词，例如将 “man is mortal” 反转为 “mortal is man”，且不使用额外空间。

### Solution

```c
void main()
{
    char a[30], *p;
    int x, k, c, f = 0;
    p = a;
    printf("\nEnter a sentence ");
    gets(a);
    k = strlen(a);
    for (f = 0; a[f] != '\0'; f++);
    while (k > f)
    {
        c = 0;
        while (p[k - 1] != ' ')
        {
            for (x = k; x > 0; x--)
                p[x] = p[x - 1];
            p[0] = p[k];
            c++;
        }
        k = c;
        p++;
        c;
        for (x = k; x > 0; x--)
            p[x] = p[x - 1];
        p[0] = ' ';
        k--;
        p++;
    }
    p[k] = 0;
    puts(a);
    getch();
}
```

### Explanation

要求是按单词反转字符串，如问题中所示。要反转的字符串由用户输入并存储在字符数组 a 中。我们首先计算第一个空格的位置并将其存储在 f 中，将字符串长度存储在 k 中，并让 p 指向 a。然后我们采用一个循环，该循环持续到 k 和 f 的值相同为止。每次我们将字符向右循环移位，直到找到一个空格，这标志着单词的结束，并更新 p 以指向单词的末尾。我们以同样的方式继续移位直到下一个空格，并将指针 p 更新到下一个空格或单词末尾。当循环终止时，字符串 a 将包含按单词反转后的字符串。

