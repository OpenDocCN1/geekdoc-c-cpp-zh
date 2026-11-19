

整数。如果发生这种情况，在从较短文件中读完整数后，程序会将较长输入文件中剩余的整数复制到输出文件。程序不知道两个文件中各存储了多少个整数。程序忽略每行中的空格，也忽略空行。为简单起见，程序不考虑整数的溢出或下溢。以下程序解决了这个问题：

```c
// CH09:addint.c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char * argv[])
{
if (argc < 4) { return EXIT_FAILURE; } // need two inputs + one output
FILE * fin;
FILE * fout;
fin1 = fopen(argv[1], "r");
if (fin1 == NULL) { return EXIT_FAILURE; } // fail to open
fin2 = fopen(argv[2], "r");
if (fin2 == NULL)
{
fclose (fin1); // need to close opened file
return EXIT_FAILURE;
}
// open the output file
FILE * fout;
fout = fopen(argv[3], "w");
if (fout == NULL)
{
fclose (fin1);
fclose (fin2);
return EXIT_FAILURE;
}
int val1;
int val2;
int in1ok = 1; // can still read input file 1
int in2ok = 1; // can still read input file 2
// continue as long as one file still has numbers
while ((in1ok == 1) || (in2ok == 1))
{
val1 = 0; // reset the values before reading from files
val2 = 0;
if (fscanf(fin1, "%d", &val1) != 1) // do not use == 0
{
in1ok = 0; // cannot read input file 1 any more
}
if (fscanf(fin2, "%d", &val2) != 1)
{
in2ok = 0; // cannot read input file 1 any more
}
if ((in1ok == 1) || (in2ok == 1))
{
fprintf(fout, "%d\n", val1 + val2); // save the sum
}
}
/* close the files */
fclose (fin1);
fclose (fin2);
fclose (fout);
return EXIT_SUCCESS;
}
```

第6行检查是否提供了足够的参数。第9行和第11行打开输入文件。对于fopen，第一个参数是文件名（argv[1]或argv[2]）。第二个参数指示文件是用于读取还是写入："r"表示读取；"w"表示写入；"a"表示追加。如果fopen失败，则程序返回EXIT_FAILURE。请记住关闭所有成功打开的文件；否则，程序会泄漏fopen分配的内存。在第12行，程序未能打开第二个文件，因此在返回前需要关闭先打开的第一个文件。第19行以写入方式打开文件，因为第二个参数是"w"。使用"w"时请小心。如果文件已存在，此fopen将擦除文件的内容。第31行的条件表示"如果一个（或两个）文件仍有数字，则继续"。这处理了两个文件整数数量不同的情况。变量in1ok和in2ok在第35行和第39行更新。

请注意，当文件到达末尾时，fscanf返回EOF，而不是0。第35行和第39行的一个常见错误是使用== 0。由于EOF是-1，如果在这两行将!= 1替换为== 0，则if条件将不满足。因此，in1ok和in2ok永远不会变为0，程序也不会停止。如果程序成功从两个文件中的至少一个读取数据，则程序将和写入输出文件。第33行和第34行将值重置为零。这是必要的，因为一个文件可能已经到达末尾，而调用fscanf不会更新val1和val2中的一个。

此程序不考虑整数的溢出或下溢。这是什么意思？当程序考虑整数变量时，变量的大小是固定的（取决于机器）。假设一个整数有4字节，即sizeof(int)为4。一个字节是8位，每位可以保存0或1。因此，4字节整数可以容纳32位，即2^32个可能值。可能值包括正整数和负整数。整数可以容纳2^31 - 1（2147483647）到 -2^31（-2147483648）之间的值。如果文件包含大于2147483647或小于-2147483648的数字，此程序无法工作。因此，如果输入数字太大或太小，程序的行为未指定。

## 9.3 读取和写入字符串

程序如何读取字符串，例如某人的姓名？有几种解决方案。一种方案使用fgetc一次读取一个字符。另一种方案使用带%s的fscanf。

```c
// CH09:fscanfstr.c
#include <stdio.h>
#define MAXSIZE 6
int main(int argc, char * argv[])
{
    FILE * fptr;
    if (argc < 2)
    {
        printf("Need to provide the file's name.\n");
        return EXIT_FAILURE;
    }
    fptr = fopen(argv[1], "r");
    if (fptr == NULL)
    {
        printf("fopen fail.\n");
        return EXIT_FAILURE;
    }
    char buffer[MAXSIZE];
    while (fscanf(fptr, "%5s", buffer) == 1)
    {
        printf("%s\n", buffer);
    }
    fclose(fptr);
    return EXIT_SUCCESS;
}
```

第20行通过在fscanf中使用%s一次读取一个单词。该函数通过查找空格和换行字符（\n）来区分单词。在%和s之间添加一个数字告诉fscanf限制单词中的字符数。这将单词长度限制为5个字符。字符串以'\0'结尾。因此，缓冲区（第19行）的长度必须至少比%和s之间的数字大1，以容纳'\0'。如果%和s之间没有数字，且文件中的单词很长，则程序会用完缓冲区的内存空间，并越界写入。发生这种情况时，由于无效内存访问，程序的行为是未定义的。重要的是要确保无论输入数据如何，程序都不能有无效内存访问。否则，恶意用户可能能够引起无效内存访问，称为“缓冲区溢出攻击”——一种常见的安全攻击形式。

C提供了另一种从文件读取数据的方法：fgets可以跨越空格读取。相比之下，fscanf在遇到空格时停止读取。fgets函数接受三个参数：

- 用于存储数据的字符数组的起始地址。
- 要读取的字符数。
- 要读取的FILE *。

如果第二个参数是n，则函数从文件中读取最多n - 1个字符。fgets函数会自动添加结束字符'\0'。如果（1）在读取n - 1个字符之前出现换行字符，或（2）文件已到达末尾，则函数可能读取更少的字符。请注意，fgets在读取空格时不会停止。它可以读取同一行中的多个单词，即使这些单词由一个或多个空格分隔。对于fscanf，%和s之间的大小是可选的。对于fgets，大小是必需的参数。如果fgets成功从文件中读取任何内容，则它返回第一个参数的值，即用于存储数据的起始地址。如果fgets未能从文件中读取任何内容，则它返回NULL。

以下程序逐行读取文件并计算行数。我们假设每行的最大长度为80个字符，即每80个字符内至少出现一个'\n'。

```c
// CH09:fgets.c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#define MAX_LINE_LENGTH 81
// assume that the maximum length of each line is 81
int main(int argc, char *argv[])
{
    FILE *fptr;
    int numline = 0; // must initialize to zero
    char oneline[MAX_LINE_LENGTH];
    if (argc < 2)
    {
        // must check argc before using argv[1]
        printf("Need to provide the file's name.\n");
        return EXIT_FAILURE;
    }
    fptr = fopen(argv[1], "r");
    if (fptr == NULL)
    {
        printf("fopen fail.\n");
        // do not call fclose(fptr) here
        return EXIT_FAILURE;
    }
    printf("The name of the file is %s.\n", argv[1]);
    while (fgets(oneline, MAX_LINE_LENGTH, fptr) != NULL)
    {
        numline++;
    }
    fclose(fptr);
    printf("The file has %d lines.\n", numline);
    return EXIT_SUCCESS;
}
```

当程序无法再从文件中读取时，fgets返回NULL。这意味着已到达文件末尾。C库中有一个名为getline的函数，可用于读取任意大小的一行。以下是使用getline的示例：

```c
// modified from Linux Programmers' Manual
FILE * stream;
char * line = NULL; // must initialize to NULL
size_t len = 0;
ssize_t nread;
if (argc != 2)
```

