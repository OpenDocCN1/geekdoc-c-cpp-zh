

## 图 11.1 制作文本文件备份副本的程序

```
1. /*
2.  * Makes a backup file. Repeatedly prompts for the name of a file to
3.  * back up until a name is provided that corresponds to an available
4.  * file. Then it prompts for the name of the backup file and creates
5.  * the file copy.
6.  */
7. 
8. #include <stdio.h>
9. #define STRSIZ 80
10. 
11. int
12. main(void)
13. {
14.     char  in_name[STRSIZ],        /* strings giving names
15.          out_name[STRSIZ];       /* of input and backup files */
16.     FILE  *inp,                   /* file pointers for input and
17.          *outp;                   /* backup files */
18.     char  ch;                     /* one character of input file */
19. 
20.     /* Get the name of the file to back up and open the file for input */
21.     printf("Enter name of file you want to back up > ");
22.     for (scanf("%s", in_name);
23.          (inp = fopen(in_name, "r")) == NULL;
24.          scanf("%s", in_name))
25.         printf("Cannot open %s for input\n", in_name);
26.     printf("Re-enter file name > ");
27.     }
28. 
29.     /* Get name to use for backup file and open file for output */
30.     printf("Enter name for backup copy > ");
31.     for (scanf("%s", out_name);
32.          (outp = fopen(out_name, "w")) == NULL;
33.          scanf("%s", out_name))
34.         printf("Cannot open %s for output\n", out_name);
35.     printf("Re-enter file name > ");
36.     }
37. 
38.     /* Make backup copy one character at a time */
39.     for (ch = getc(inp); ch != EOF; ch = getc(inp))
40.         putc(ch, outp);
/* Close files and notify user of backup completion */
fclose(inp);
fclose(outp);
printf("Copied %s to %s.\n", in_name, out_name);
return(0);
}
```

无法成功打开；在这种情况下，用户将被要求重新输入文件名。

在下一个程序段中，使用类似的 for 循环来获取输出文件的名称并打开该文件，将文件指针存储在 outp 中。

接下来的 for 循环操作的不是标准 I/O 流，而是通过文件指针 inp 和 outp 访问的输入和输出文件。函数 getc 被反复调用，一次从输入文件中读取一个字符，而 putc 将这些字符回显到输出文件。当复制完成后，fclose 的调用会在向输出文件写入 <eof> 后释放这两个文件。

图 11.2 显示了文件备份程序使用的输入和输出流。

## 图 11.2
文件备份程序的输入和输出流

![](img/944e01ebbdc28f505e9d5f582696b394_658_0.png)

## 第 11.1 节练习

### 自查

- 1. 假设以下问题使用如下声明：

```
double x;
int n;
char ch, str[40];
```

执行以下每个输入操作后，指明这些变量的内容。假设 indata 访问的文件包含给定的数据，并且每个字母分组的操作都发生在程序开头，紧随打开文件的语句之后。

```
123 3.145 xyz
35 z
```

- a. fscanf(indata, "%d%lf%s%c", &n, &x, str, &ch);

- b. fscanf(indata, "%d%lf", &n, &x);
  fscanf(indata, "%s%c", str, &ch);

- c. fscanf(indata, "%lf%d%c%s", &x, &n, &ch, str);

- d. fscanf(indata, "%s%s%s%d%c%c", str, str, str, &n, &ch, &ch);

- 2. 列出我们学过的需要文件指针参数的库函数。

- 3. 我们在第 10 章中用于扫描一个复数的函数 scan_complex 的代码如下，其中添加了一些空白。填写空白以创建 fscan_complex，这是一个除了 complex_t 输出参数外还接受文件指针参数的函数。此函数应从文件指针访问的文件中扫描一个复数。

```
/*
* Complex number ________ input function returns standard
* scanning error code
* 1 => valid scan, 0 => error, negative EOF value =>
* end of file
*/
int
fscan_complex(__________complex_t *c) /* output - address of complex
variable to fill */
{
    int status;
    status = fscanf(_________, " %lf%lf, %c->real, %c->imag;
    if (status == 2)
        status = 1;
else if (status != EOF)
    status = 0;

return (status);
}
```

### 编程

- 1. 重写图 11.1 中的文件备份程序，使其使用带有文件指针参数的函数来执行实际的文件复制。

## 11.2 二进制文件

当使用文本文件存储数据时，程序必须花费大量精力将输入文件的字符流转换为二进制整数、double 类型的尾数和指数以及字符串，这些是主内存中相同数据的表示形式。程序必须再次花费时间将内部数据格式转换回字符流，以存储到文本输出文件中。在 C 程序中，这些转换由 scanf 和 fprintf 等函数执行。

许多程序生成的输出文件被用作其他程序的输入文件。如果不需要人类阅读文件，那么第一个程序将其内部数据格式转换为字符流，然后第二个程序又必须应用逆转换从字符流中提取所需数据，这是计算机时间的浪费。我们可以通过使用二进制文件而不是文本文件来避免这种不必要的转换。

二进制文件 包含二进制数的文件，这些二进制数是每个文件组件的计算机内部表示

二进制文件是通过执行程序创建的，该程序直接将每个文件组件的计算机内部表示存储在文件中。例如，图 11.3 中的代码片段创建了一个名为“nums.bin”的二进制文件，其中包含从 2 到 500 的偶数整数。

如图 11.3 所示，二进制文件的声明方式与文本文件完全相同。fopen 和 fclose 函数的使用方式与文本文件相同，只是

## 图 11.3 创建整数二进制文件

```
1 FILE *binaryp;
2
3 int i;
4
5 binaryp = fopen("nums.bin", "wb");
6
7 for (i = 2; i <= 500; i += 2)
8 fwrite(&i, sizeof (int), 1, binaryp);
9 fclose(binaryp);
```

fopen 的第二个参数对于输出文件是“wb”（写二进制），对于输入文件是“rb”（读二进制）。但是，用于将值复制到文件的不同 stdio 库函数是 fwrite，它有四个输入参数。第一个参数是要复制到文件的第一个内存单元的地址。在图 11.3 中，我们希望将变量 i 的内容复制到文件，因此我们将 i 的地址（&i）作为第一个参数提供给 fwrite。

sizeof 运算符 查找用于存储数据类型的字节数

fwrite 函数的第二个参数是为一个组件复制到文件的字节数。在第 1 章中，我们指出内存单元是称为字节的较小单元的集合，而字节是表示一个字符所需的存储量。C 运算符 sizeof 可以应用于任何数据类型名称，以查找当前实现用于存储该数据类型的字节数。例如，这些语句将打印一句指示一个整数占用多少字节。

```
printf("An integer requires %d bytes ", sizeof(int));
printf("in this implementation.\n");
```

sizeof 运算符可以应用于内置类型和用户定义类型。fwrite 的第三个参数是要写入二进制文件的值的数量。在我们的示例中，我们一次写入一个整数，因此我们将常数 1 作为此参数。但是，可以通过将数组的大小作为第三个参数，仅用一次 fwrite 调用来保存整个数组的内容。fwrite 的最后一个参数是指向正在创建的文件的文件指针，即之前使用 fopen 函数以“wb”模式打开的文件。例如，如果数组 score 是一个包含十个整数的数组，则语句

```
fwrite(score, sizeof(int), 10, binaryp);
```

将整个数组写入输出文件。

使用 fwrite 将整数变量 i 的值写入二进制文件比将 i 写入文本文件更快。例如，如果 i 的值为 244，则 for 循环中的语句

```
fwrite(&i, sizeof(int), 1, binaryp);
```

将 i 的内部二进制表示从内存复制到由 binaryp 访问的文件。如果您的计算机使用两个字节来存储 int 值，则存储最高位的字节将包含全零，而存储最低位的字节将包含二进制字符串 11110100（244 = 128 + 64 + 32 + 16 + 4）。这两个字节都将作为下一个文件组件写入磁盘。

假设 textp 是指向文本输出文件的指针，则语句

```
fprintf(textp, "%d ", i);
```

将 i 的值以四个字符（四个字节）写入文件。计算机必须首先将 i 中的二进制值转换为字符串“244”，然后将字符 2、4、4 和空格的二进制代码写入文件。显然，进行转换并复制每个字符所需的时间比将内部二进制表示复制到磁盘要长。此外，还需要两倍的磁盘空间

