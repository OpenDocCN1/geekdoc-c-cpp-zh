

### get_params 的算法

![](img/e2e5ec857f54673e4aa2136a3f11f564_672_0.png)

- 1. 将 `params` 初始化为允许最广泛的搜索。
- 2. 显示菜单并获取响应以存储在 choice 中。
- 3. 当 choice 不为 'q' 时重复。
- 4. 选择适当的提示并获取新参数值。
- 5. 显示菜单并获取响应以存储在 choice 中。
- 6. 返回搜索参数。

函数 display_match 必须检查每个库存编号在低界和高界之间的文件记录。如果记录满足搜索参数，则将其显示。如果未找到匹配项，函数 display_match 还会打印一条消息。该函数的局部变量、算法和结构图如下（参见图 11.7）。

### display_match 的局部变量

```
product_t next_prod    /* the current product */
int no_matches         /* a flag indicating whether or
                        not there are any matches */
```

### display_match 的算法

- 1. 将 `no_matches` 初始化为 true(1)。
- 2. 前进到库存编号在范围内的第一条记录。
- 3. 当当前库存编号仍在范围内时重复
- 4. 如果搜索参数匹配
- 5. 显示产品并将 `no_matches` 设置为 false(0)。
- 6. 获取下一个产品记录。
- 7. 如果没有匹配项
- 8. 打印无可用产品的消息。

### 图 11.7 display_match 的结构图

![](img/e2e5ec857f54673e4aa2136a3f11f564_673_0.png)

## 函数子程序的实现

图 11.8 显示了函数 display_match、menu_choose 和 match 的代码，以及函数 show 的存根。

### 图 11.8 函数 display_match、menu_choose 和 match

```
/*
 * Displays a lettered menu with the current values of search parameters.
 * Returns the letter the user enters. A letter in the range a..h selects
 * a parameter to change; q quits, accepting search parameters shown.
 * Post: first nonwhitespace character entered is returned
 */
char
menu_choose(search_params_t params) /* input - current search parameter
                                        bounds                    */
{
   char choice;

   printf("Select by letter a search parameter to set or enter");
   printf("q to\naccept parameters shown.\n\n");
   printf(" Search parameter ");
   printf("Current value\n\n");
   printf("a) Low bound for stock number %4d\n",
          params.low_stock);
   printf("b) High bound for stock number %4d\n",
          params.high_stock);
   printf("c) Low bound for category %s\n",
          params.low_category);
   printf("d) High bound for category %s\n",
          params.high_category);
   printf("e) Low bound for technical description %s\n",
          params.low_tech_descript);
   printf("f) High bound for technical description %s\n",
          params.high_tech_descript);
   printf("g) Low bound for price $%7.2f\n",
          params.low_price);
   printf("h) High bound for price $%7.2f\n\n",
          params.high_price);
   printf("Selection> ");
   scanf(" %c", &choice);
   return (choice);
}
/*
 * Determines whether record prod satisfies all search parameters
 */
int
match(product_t prod, /* input - record to check */
      search_params_t params) /* input - parameters to satisfy */
{
   return (strcmp(params.low_category, prod.category) <= 0 &&
           strcmp(prod.category, params.high_category) < 0 &&
           strcmp(params.low_tech_descript, prod.tech_descript) <= 0 &&
           strcmp(prod.tech_descript, params.high_tech_descript) < 0 &&
           params.low_price <= prod.price &&
           prod.price <= params.high_price);
}
/*
 * *** STUB ***
 *
 * Displays each field of prod. Leaves a blank line after the product
 * display.
 */
void
show(product_t prod)
{
    printf("Function show entered with product number %d\n",
            prod.stock_num);
}
/*
 * Displays records of all products in the inventory that satisfy search
 * parameters.
 * Pre: database accesses a binary file of product_t records that has
 *      been opened as an input file, and params is defined
 */
void
display_match(FILE           *databasep,  /* file pointer to binary
                                     */   /* database file */
            search_params_t params)   /* input - search parameter bounds */
{
    product_t next_prod;        /* current product from database */
    int     no_matches = 1;     /* flag indicating if no matches have
                                */   /* been found */
    int     status;             /* input file status */
    /*
     * Advances to first record with a stock number greater than or
     * equal to lower bound.
     */
    for (status = fread(&next_prod, sizeof (product_t), 1, databasep);
         status == 1 && params.low_stock > next_prod.stock_num;
         status = fread(&next_prod, sizeof (product_t), 1, databasep))
        {}
    /* Displays a list of the products that satisfy the search
    parameters
    printf("\nProducts satisfying the search parameters:\n");
    while (next_prod.stock_num <= params.high_stock &&
    if (match(next_prod, params)) {
        no_matches = 0;
        show(next_prod);
    }
    status = fread(&next_prod, sizeof (product_t), 1, databasep);
    }
    /* Displays a message if no products found */
    if (no_matches)
        printf("Sorry, no products available\n");
}
```

## 第 11.3 节练习

### 自我检查

- 1. 您将使用什么值作为搜索参数界限来回答本节开头列出的问题？
- 2. 我们的数据库搜索程序中哪个函数确定特定记录是否匹配搜索参数？哪个函数显示每个匹配的记录？
- 3. 为什么函数 match 不需要检查产品的 stock_num 字段？

### 编程

- 1. 编写数据库查询问题中描述的函数 get_params 和 show。由于 get_params 调用函数 menu_choose，您对 get_params 算法步骤 4 的实现必须确保考虑到 menu_choose 不会验证用户输入的值。
- 2. 编写一个 void 函数 make_product_file，将包含产品信息的文本文件转换为 product_t 结构的二进制文件。该函数的参数是文本输入和二进制输出文件的文件指针。

## 11.4 常见编程错误

任何编程语言中的文件处理都有许多陷阱；C 语言也不例外。请记住，为要处理的每个文件声明一个文件指针变量（类型 FILE*）。由于 C 语言不区分访问文本文件和访问二进制文件的文件指针类型，因此很容易将文件指针与错误的库函数一起使用。在同时操作两种文件类型的程序中，为文件指针选择能提醒您所访问文件类型的名称。例如，您可以为文本文件指针选择包含“_txt_”的名称，为二进制文件指针选择包含“_bin_”的名称。

同样重要的是，请记住库函数 `fscanf`、`fprintf`、`getc` 和 `putc` 仅用于文本 I/O；函数 `fread` 和 `fwrite` 专用于二进制文件。在使用这些函数时，您应该随时准备好本章中的摘要表以供参考，以帮助理清参数顺序。`fprintf`、`fscanf` 和 `getc` 将文件指针作为第一个参数，而 `putc`、`fread` 和 `fwrite` 将其作为最后一个参数，这一事实起初确实令人困惑。

如果允许程序用户输入要处理的文件名，您将有两个标识文件的变量——一个保存其名称（字符串），另一个保存文件访问的指针。请务必记住，使用文件 _name_ 的唯一文件操作是对 `fopen` 的调用。请记住，通过调用 `fopen` 并将第二个参数设为“w”或“wb”来打开文件以进行输出，通常会导致任何与第一个参数匹配的现有文件丢失。

很容易忘记二进制文件不能使用编辑器或字处理器程序创建、查看或修改。相反，它们必须由读取值到或从与二进制文件元素相同类型的变量写入值的程序来创建和解释。

## 章节复习

- 1. 文本文件是字符代码的连续流，可以视为由换行符分成行。
- 2. 处理文本文件需要在主内存和磁盘存储之间传输字符序列。
- 3. 为了作为数字处理，从文本文件输入的字符串必须转换为不同的格式，例如 `int` 或 `double`，以便在内存中存储。将数值输出到文本文件需要将内部格式转换回字符序列。
- 4. 二进制文件允许使用计算机的内部数据格式存储信息。在主存储器和辅助存储器之间传输值时，不会因转换而损失时间或精度。
- 5. 二进制文件不能使用字处理器创建，在屏幕上显示或打印时也没有意义。

