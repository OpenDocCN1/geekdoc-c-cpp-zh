

### 图 11.7 display_match 的结构图

![](img/944e01ebbdc28f505e9d5f582696b394_673_0.png)

- 7. 如果没有匹配项
- 8. 打印“无可用产品”消息。

## 函数子程序的实现

图 11.8 显示了函数 display_match、menu_choose 和 match 的代码，以及函数 show 的存根。

### 图 11.8 函数 display_match、menu_choose 和 match

```c
/*
 * Displays a lettered menu with the current values of search parameters.
 * Returns the letter the user enters. A letter in the range a..h selects
 * a parameter to change; q quits, accepting search parameters shown.
 * Post: first nonwhitespace character entered is returned
 */
char
menu_choose(search_params_t params) /* input - current search parameter
                                     bounds
*/
{
   char choice;

   printf("Select by letter a search parameter to set or enter");
```

### 图 11.8（续）

```c
14. printf("q to\naccept parameters shown.\n\n");
15. printf(" Search parameter
16. printf("Current value\n\n");
17. printf("|a| Low bound for stock number %4d\n",
18. params.low_stock);
19. printf("|b| High bound for stock number %4d\n",
20. params.high_stock);
21. printf("|c| Low bound for category %s\n",
22. params.low_category);
23. printf("|d| High bound for category %s\n",
24. params.high_category);
25. printf("|e| Low bound for technical description %s\n",
26. params.low_tech_descript);
27. printf("|f| High bound for technical description %s\n",
28. params.high_tech_descript);
29. printf("|g| Low bound for price %7.2f\n",
30. params.low_price);
31. printf("|h| High bound for price %7.2f\n\n",
32. params.high_price);
33.
34. printf("Selection> ");
35. scanf(" %c", &choice);
36.
37. return (choice);
38. }
39.
40. /*
41. * Determines whether record prod satisfies all search parameters
42. */
43. int
44. match(product_t prod, /* input - record to check */
45. search_params_t params) /* input - parameters to satisfy */
46. {
47. return (strcmp(params.low_category, prod.category) <= 0 &&
48. strcmp(prod.category, params.high_category) <= 0 &&
49. strcmp(params.low_tech_descript, prod.tech_descript) <= 0 &&
50. strcmp(prod.tech_descript, params.high_tech_descript) <= 0 &&
51. params.low_price <= prod.price &&
52. prod.price <= params.high_price);
53. }
```

### 图 11.8（续）

```c
/**
 * *** STUB ***
 * Displays each field of prod. Leaves a blank line after the product
 * display.
 */
void
show(product_t prod)
{
    printf("Function show entered with product number %d\n",
           prod.stock_num);
}

/**
 * Displays records of all products in the inventory that satisfy search
 * parameters.
 * Pre: database accesses a binary file of product_t records that has
 *      been opened as an input file, and params is defined
 */
void
display_match(FILE           *databasep, /* file pointer to binary
               database file */
               search_params_t params)  /* input - search parameter bounds */
{
    product_t next_prod;    /* current product from database */
    int     no_matches = 1; /* flag indicating if no matches have
                               been found */
    int     status;         /* input file status */

    /* Advances to first record with a stock number greater than or
       equal to lower bound. */
    for (status = fread(&next_prod, sizeof (product_t), 1, databasep);
         status == 1 && params.low_stock > next_prod.stock_num;
         status = fread(&next_prod, sizeof (product_t), 1, databasep)) {}

    /* Displays a list of the products that satisfy the search
       parameters */
    printf("\nProducts satisfying the search parameters:\n");
    while (next_prod.stock_num <= params.high_stock &&
           status == 1) {
```

### 图 11.8（续）

```c
94. if (match(next_prod, params)) {
95.     no_matches = 0;
96.     show(next_prod);
97. }
98. status = fread(&next_prod, sizeof (product_t), 1, databasep);
99. }
100.
101. /* Displays a message if no products found */
102. if (no_matches)
103.     printf("Sorry, no products available\n");
104. }
```

## 第 11.3 节练习

### 自查

- 1. 你会使用什么值作为搜索参数边界来回答本节开头列出的问题？
- 2. 我们的数据库搜索程序中哪个函数确定特定记录是否匹配搜索参数？哪个函数显示每个匹配的记录？
- 3. 为什么函数 match 不需要检查产品的 stock_num 字段？

### 编程

- 1. 编写数据库查询问题中描述的函数 get_params 和 show。由于 get_params 调用函数 menu_choose，你对 get_params 算法步骤 4 的实现必须考虑到 menu_choose 不会验证用户输入的值这一事实。
- 2. 编写一个 void 函数 make_product_file，将包含产品信息的文本文件转换为 product_t 结构体的二进制文件。该函数的参数是指向文本输入文件和二进制输出文件的文件指针。

## 11.4 常见编程错误

任何编程语言中的文件处理都有许多陷阱；C 语言也不例外。请记住，为要处理的每个文件声明一个文件指针变量（类型 FILE*）。由于 C 语言对访问文本文件的文件指针和访问二进制文件的文件指针不做类型区分，因此很容易将错误的库函数与文件指针一起使用。在同时处理这两种文件类型的程序中，为文件指针选择能提醒你所访问文件类型的名称。例如，你可以为文本文件指针选择包含“_txt”的名称，为二进制文件指针选择包含“_bin”的名称。

同样重要的是，你要记住库函数 fscanf、fprintf、fgetc 和 fputc 仅用于文本 I/O；函数 fread 和 fwrite 专用于二进制文件。在使用这些函数时，你应该随手查阅本章中的摘要表，以帮助理清它们参数的顺序。fprintf、fscanf 和 fgetc 将文件指针作为第一个参数，而 putc、fread 和 fwrite 将其作为最后一个参数，这一点起初确实令人困惑。

如果你允许程序用户输入要处理的文件名，你将有两个标识文件的变量——一个保存其名称（字符串），另一个保存文件访问的指针。必须记住，使用文件名的唯一文件操作是对 fopen 的调用。请记住，通过调用 fopen 并将第二个参数设置为“w”或“wb”来打开用于输出的文件，通常会导致任何与第一个参数匹配的现有文件丢失。

很容易忘记二进制文件不能使用编辑器或文字处理程序创建、查看或修改。相反，它们必须由读取值到变量或从变量写入值的程序来创建和解释，这些变量的类型与二进制文件的元素相同。

## 章节回顾

- 1. 文本文件是字符代码的连续流，可以视为由换行符分成行。
- 2. 处理文本文件需要在主内存和磁盘存储之间传输字符序列。
- 3. 为了作为数字进行处理，从文本文件输入的字符串必须转换为不同的格式（如 int 或 double）以存储在内存中。将数值输出到文本文件需要将内部格式转换回字符序列。
- 4. 二进制文件允许使用计算机的内部数据格式存储信息。在主存储器和辅助存储器之间传输值时，既不会损失时间也不会损失精度。
- 5. 二进制文件不能使用文字处理程序创建，在屏幕上显示或打印时也没有意义。

## 新的 C 语言结构

| 语句 | 效果 |
| :--- | :--- |
| **声明** | |
| `char name_txt_in[50], name_bin_out[50];` | 声明两个字符串变量，其名称暗示它们可用于保存用于输入的文本文件和二进制输出文件的名称。 |
| `FILE *text_inp, *text_outp, *bin_inp, *bin_outp;` | 声明四个文件指针变量。 |
| **对 stdio 库的调用** | |
| `text_inp = fopen("name_txt_in", "r"); text_outp = fopen("result.txt", "w"); bin_inp = fopen("data.bin", "rb"); bin_outp = fopen(name_bin_out, "wb");` | 将 "data.bin" 和名称为 `name_txt_in` 值的文件作为输入文件打开；将 "result.txt" 和名称为 `name_bin_out` 值的文件作为输出文件打开。访问打开文件的指针存储在文件指针变量 `text_inp`、`text_outp`、`bin_inp` 和 `bin_outp` 中。 |
| `fscanf(text_inp, "%s%d%lf", animal, &age, &weight);` | 从文件指针 `text_inp` 访问的文本文件中复制字符串、int 和 double 值，将值存储在变量 `animal`、`age` 和 `weight` 中。 |
| `fprintf(text_outp, "(% .2f, % .2f)", x, y);` | 将括号括起来的 `x` 和 `y` 的值（保留两位小数）写入文件指针 `text_outp` 访问的文本输出文件。 |
| `nextch = getc(text_inp);` | 将文件指针 `text_inp` 访问的文本文件中的下一个可用字符存储在 `nextch` 中，如果没有剩余字符，则存储整数 EOF 值。 |
| `putc(ch, text_outp);` | 将 `ch` 的值复制到文件指针 `text_outp` 访问的文本输出文件中。 |
| `fread(&var, sizeof (double), 1, bin_inp);` | 将文件指针 `bin_inp` 访问的二进制输入文件中的下一个值复制到类型 `double` 的变量 `var` 中。 |
| `fwrite(&insect, sizeof (insect_t), 1, bin_outp);` | 将类型 `insect_t` 变量 `insect` 的值复制到文件指针 `bin_outp` 访问的二进制输出文件中。 |
| `fclose(text_outp);` | 在写入 `eof` 字符后关闭文件指针 `text_outp` 访问的文本文件。 |
| `fclose(bin_inp);` | 关闭由 `bin_inp` 访问的二进制文件，使其不再可用作输入源。 |

