

每行有七列。第一列显示地址。其余六列显示内容。

## 27.3 解压缩

解压缩是压缩的逆过程。解压缩程序需要将压缩文件中的三个部分分开：(1) 树的描述，(2) 原始文件的长度，以及 (3) 由编码表示的字母。解压缩程序不需要统计字母出现的次数。相反，它可以直接读取压缩树。压缩树由后序规则描述：(1) 叶子节点通过在字母前加 1 来打印；(2) 非叶子节点打印为 0。因此，当看到 1 时，应紧跟一个字母，这会为该字母创建一个树节点。当看到 0 时，它是一个非叶子节点，作为最近两个节点的父节点。请参考第 361 页上的此树描述。

```
`idig01a0le1fic01h1b00000`
```

![](img/53ef1200f60fbd6d474acc5e9724d107_397_0.png)

**图 27.8：** 从后序描述创建压缩树的过程。最近添加的节点位于链表的开头；因此，链接的方向与图 27.3 相反。实线表示树节点；虚线表示列表节点。

让我们根据此描述重建树。读取 `1d1g` 后，添加了两个树节点，它们由两个列表节点连接，如图 27.8 (a) 所示。接下来，读取 0，两个树节点共享同一个父节点，如图 27.8 (b) 所示。此时，只有一个列表节点。读取 `1a` 添加另一个树节点，如图 27.8 (c) 所示。下一个 `0` 使两个最近的树节点成为兄弟节点，如图 27.8 (d) 所示。读取 `1eifc` 后，列表节点和树节点如图 27.8 (e) 所示。下一个 `0` 创建一个树节点并使两个最近的树节点成为兄弟节点，如图 27.8 (f) 所示。图 27.8 (g) 显示了读取 `1h1b0` 后的树。剩余的 `0` 将像图 27.2 (a) 那样构建树。读取树后，解压缩程序读取一个整数作为原始文件的长度。

重建树并读取长度后，解压缩程序读取编码以获取原始数据。此过程遵循以下步骤：(1) 从根节点开始；(2) 从压缩文件中读取一位；(3) 如果该位是 `0`，移动到左子节点。如果该位是 `1`，移动到右子节点。(4) 当遇到叶子节点时，打印该节点存储的字母。返回根节点。重复这四个步骤，直到打印出足够的字母（基于原始文件的长度）。

## 27.4 实现

### 27.4.1 测试用例生成器

这是本书中最复杂的程序。我们将花些时间解释程序是如何编写和测试的。让我们从测试用例开始。这是表 27.1 (a) 中的用例。第一列是字母。第二列是出现次数。

| 编号 | 字母 | 出现次数 |
|-----|--------|-------------|
| 1 | a | 54 |
| 2 | b | 21 |
| 3 | c | 18 |
| 4 | d | 24 |
| 5 | e | 63 |
| 6 | f | 12 |
| 7 | g | 27 |
| 8 | h | 21 |

一个程序将这些测试用例转换为字母。这是转换后的结果。

```
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaabbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
ccccccccccccccccccccdddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
ooooooooooooooooooooooooooooooooooooooooffffffffffffffffggggggggggggggggggggggggggggggggggghhhhh
hhhhhhhhhhhhhhhhhh
```

这是表 27.1 (b) 中的用例。

| 编号 | 字母 | 出现次数 |
|-----|--------|-------------|
| 1 | a | 116 |
| 2 | b | 12 |
| 3 | c | 20 |
| 4 | d | 16 |
| 5 | e | 160 |
| 6 | f | 36 |
| 7 | g | 12 |
| 8 | h | 28 |

这是表 27.1 (b) 的转换结果。

```
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee
cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc
hhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhh
```

这是转换后的程序：

```
// CH27: testgen.c.
// convert a test case from letter-occurrence pairs to print the letters
// for example, if input is a 23, this program prints a 23 times
#include <stdio.h>
#include <stdlib.h>
#define NUMCHAR 256
int main(int argc, char ** argv)
{
if (argc != 3) { return EXIT_FAILURE; }
FILE * iptr = fopen(argv[1], "r");
if (iptr == NULL) { return EXIT_FAILURE; }
int occur[NUMCHAR] = {0};
char val;
int count;
while (fscanf(iptr, "%c %d\n", &val, &count) == 2)
{
// printf("%c %d\n", val, count);
if (occur[(int)val] != 0)
{
printf("Repeated character %c\n", val);
occur[(int)val] = count;
}
fclose(iptr);
FILE * optr = fopen(argv[2], "w");
int ind;
for (ind = 0; ind < NUMCHAR; ind ++)
{
for (count = 0; count < occur[ind]; count ++)
{
fprintf(optr, "%c", ind);
}
}
fclose(optr);
return EXIT_SUCCESS;
}
```

### 27.4.2 main 函数

这是 main 函数：

```
// CH27:main.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "compress.h"
#include "decompress.h"
int main(int argc, char ** argv)
{
    if (argc != 5) { return EXIT_FAILURE; }
    // argv[1]: "c-" compress, "d-" decompress
    // argv[2]: input file path (including directory and file name)
    // argv[3]: output file directory (without file name)
    // argv[4]: input file name (without directory)
    int func = 0; // 0: invalid, 1: compress, 2: decompress
    if (strcmp(argv[1], "c-") == 0) { func = 1; }
    if (strcmp(argv[1], "d-") == 0) { func = 2; }
    if (func == 0) { return EXIT_FAILURE;}
    // The output is stored in the file with name argv[4]/argv[3].out
    // This program save progress in argv[4]/argv[3].progress
    int namelength = strlen(argv[3]) + strlen(argv[4]);
    char * outputname = malloc(sizeof(char) * (namelength + 10));
    char * progressname = malloc(sizeof(char) * (namelength + 10));
    strcpy(outputname, argv[3]);
    strcat(outputname, argv[4]);
    strcpy(progressname, outputname);
    strcat(progressname, ".progress");
    int rtv; // return value
    if (func == 1)
    {
        strcat(outputname, ".cmp"); // compressed file
        rtv = compress(argv[2], outputname, progressname);
    }
    if (func == 2)
    {
        strcat(outputname, ".res"); // restored text file
        rtv = decompress(argv[2], outputname, progressname);
    }
    free(outputname);
    free(progressname);
    if (rtv == 0) { return EXIT_FAILURE; }
    return EXIT_SUCCESS;
}
```

该函数接受五个参数：argv[1] 指定程序是压缩还是解压缩输入文件。输入文件的名称是 argv[2]。此名称预期包含目录，例如 original/input1。接下来的两个参数指定输出目录（例如 output/）和不含目录的文件名（例如 input1）。通过将输出目录作为参数添加，程序将输入文件与不同目录中的输出文件分开。此 main 还创建一个文件名，以 .progress 作为扩展名（第 26 行），记录程序的进度。压缩文件以 .cmp 作为扩展名（第 30 行）。解压缩文件以 .res（意为恢复）作为扩展名。

### 27.4.3 Makefile

main 函数设计为由这个 Makefile 进行测试：

```
# CH27: Makefile
WARNING = -Wall -Wshadow --pedantic
ERROR = -Werror
GCC = gcc -std=c99 -g $(WARNING) $(ERROR)
VAL = valgrind --tool=memcheck --log-file=vlog --leak-check=full --verbose
SRCS = main.c occur.c compress.c list.c tree.c bits.c decompress.c
OBJS = $(SRCS:%.c=%.o)

huffman: $(OBJS)
	$(GCC) $(OBJS) -o huffman

compress: testgen huffman
	rm -f -r compressed
	mkdir compressed
	for origpath in original/*; do \
		filename=$$(basename $$origpath); \
		./huffman c $$origpath compressed/$$filename; \
	done

decompress: compress
	rm -f -r restored
	mkdir restored
	for comppath in compressed/*cmp; do \
		filename=$$(basename $$comppath); \
		echo $$filename; \
		./huffman d $$comppath restored/$$filename; \
	done
	# compare the original with the decompressed files
	for origpath in original/*; do \
		filename=$$(basename $$origpath); \
		echo $$filename; \
		diff $$origpath restored/$$filename.cmp.res; \
	done

testgen: testgen.c
	$(GCC) testgen.c -o testgen
	for num in 1 2 3 4 5 6 7 8; do \
		./testgen cases/case$$num original/input$$num; \
	done

memory1: huffman
	$(VAL) ./huffman c original/King1963 compressed/ King1963

memory2: huffman
```

