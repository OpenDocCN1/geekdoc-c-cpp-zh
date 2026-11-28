

假设此代码存储在名为 fileseek.c 的文件中，然后编译它并在上面的 data.txt 文件上执行它，会产生以下输出：

```
ahover@video> gcc -o fileseek fileseek.c
ahover@video> fileseek data.txt
Byte 0: 97 (a)
Enter #bytes (+ or -) to move, or 0 to quit: 2
Byte 2: 99 (c)
Enter #bytes (+ or -) to move, or 0 to quit: 3
Byte 5: 102 (f)
Enter #bytes (+ or -) to move, or 0 to quit: -4
Byte 1: 98 (b)
Enter #bytes (+ or -) to move, or 0 to quit: 0
ahover@video>
```

ftell() 函数只接受一个参数，即流，并返回其当前文件指针字节值。fseek() 函数接受三个参数。第一个参数是流，第二个和第三个参数指示移动文件指针的位置。第三个参数是基值，可以指示文件开头（SEEK_SET）、文件末尾（SEEK_END）或当前文件指针位置（SEEK_CUR）。第二个参数给出相对于基值的偏移量。这些选项在操作文件指针时提供了一定的灵活性。

## 5.4.2 文件属性

如果文件仅仅是一个字节的一维数组，那么与文件关联的所有其他信息存储在哪里？系统如何知道文件上次修改的时间，或者文件是否是可执行程序，或者文件是否受写保护？系统如何知道文件的大小（字节数）？文件列表会提供关于文件的大量信息。例如：

```
ahover@video> ls -l
total 40
-rwxr--r-- 1 ahover fusion 808 Jul 5 16:58 fileseek.c
-rwxr-xr-x 1 ahover fusion 14196 May 28 16:18 ls1
-rwxr--r-- 1 ahover fusion 468 May 28 20:21 ls1.c
-rwxr--r-- 1 ahover fusion 803 Jul 5 16:58 statfile1.c
-rwxr----- 1 ahover fusion 758 Jul 5 16:58 statfile2.c
-rwxr----- 1 ahover fusion 7 Jul 5 16:58 testme.txt
ahover@video>
```

在此列表中，每一行提供关于文件的信息。文件名本身位于最右侧的列。第一列提供文件的权限，指示谁被允许访问文件，以及允许哪些类型的访问。字母 "r"、"w" 和 "x" 分别代表读取、写入和执行。第一个 rwx 适用于文件的所有者，第二个 rwx 适用于文件的组，最后一个 rwx 适用于任何用户。连字符 (-) 表示拒绝该特定权限。因此，上述列表中的文件 ls1 可以被任何人读取或执行，但只能由文件的所有者写入。文件 statfile2.c 只能由文件的所有者读取或写入，且完全无法执行。在 Unix 系统上，可以使用 chmod 系统程序更改文件的权限。例如，

```
ahover@video> chmod g+w ls1.c
ahover@video> ls -l ls1.c
-rwxrwxr-- ahover fusion 468 May 28 20:21 ls1.c
ahover@video>
```

此命令向文件的组添加了写入权限。有关 chmod 程序的完整描述可以在其 man 页面中找到。

回到文件列表，第二列标识文件的所有者，第三列标识文件的组。对于示例列表，所有文件都由用户 "ahover" 拥有，并属于组 "fusion"。组是一组协同工作的用户的名称，这些用户可能都需要访问文件。第四列标识文件的大小（以字节为单位）。因此，文件 ls1 的大小为 14,196 字节，而文件 testme.txt 仅为 7 字节。文件名之前的其余列指示文件上次修改的日期和时间。

这仅是 Unix 系统关于每个文件维护的信息的一半左右。所有这些信息都存储在系统管理的表中。可以使用 stat() 函数调用访问文件的信息。以下程序演示了其用法：

```
#include <stdio.h>
#include <sys/stat.h> /* needed for stat() function */
int main(int argc, char *argv[])
{
    struct stat fileinfo; /* returned info about file */
    int i;
    if (argc != 2)
    {
        printf("Usage: statfile filename\n");
        exit(0);
    }
    i=stat(argv[1],&fileinfo);
    if (i == -1)
    {
        printf("Unable to stat %s\n",argv[1]);
        exit(0);
    }
    printf("size: %d\n",fileinfo.st_size);
    printf("permissions: %d\n",fileinfo.st_mode);
    printf("last modified: %d\n",fileinfo.st_mtime);
}
```

请注意，该程序从不打开文件。相反，它在给定的文件名上调用 stat()。这是因为额外的文件信息不包含在作为文件的字节的一维数组中；相反，它存储在系统管理的表中。假设此代码存储在名为 statfile.c 的文件中，然后编译它并在上面的文件 ls1.c 上执行它，会产生以下输出：

```
ahover@video> gcc -o statfile statfile.c
ahover@video> statfile ls1.c
size: 468
permissions: 33188
last modified: 1212020479
ahover@video>
```

文件的大小与文件列表中显示的大小（468 字节）匹配。其他两个字段看起来很奇怪，因为它们是编码的。对于权限，每个可能的权限只需要 1 位来存储。可以使用以下代码打印出各个位：

```
for (i=9; i>=0; i--)
    if (fileinfo.st_mode & (1 << i))
        printf("1");
    else
        printf("0");
    printf("\n");
```

重新编译并运行程序后，现在会产生以下结果：

```
ahover@video> gcc -o statfile statfile.c
ahover@video> statfile ls1.c
size: 468
permissions: 33188
01100100100
last modified: 1212020479
ahover@video>
```

将序列 "-rw-r--" 与 33188 的位模式进行比较可以发现，对于每个授予的权限，相关位中都有一个值为 1：

```
-rw-r--r--
01100100100
```

文件的上次修改日期也经过编码。在 Unix 系统上，日期存储为一个整数，表示自 1970 年 1 月 1 日午夜（UTC）以来的秒数。因此，文件 ls1.c 的上次修改时间大约是 1970 年 1 月 1 日之后 12 亿秒，即 2008 年 5 月 28 日。

stat() 函数返回的信息不仅限于本节所涵盖的内容。有关完整描述可以在其 man 页面中找到。

## 5.4.3 目录

目录是文件的组织工具。它用于将一组文件分组。从技术上讲，目录是文件名及每个文件辅助信息的列表。但它可以被概念化为文件名的一维数组。例如，考虑以下文件列表：

```
ahover@video> ls -a
./ ../ data.txt fileseek.c ls1 ls1.c
ahover@video>
```

上述文件列表的目录可以写成如下形式：

| 条目 | 文件名 |
|---|---|
| 0 | ./ |
| 1 | ../ |
| 2 | data.txt |
| 3 | fileseek.c |
| 4 | ls1 |
| 5 | ls1.c |

输出在文件名列表的开头显示 ./ 和 ../。这些“文件名”用于为目录提供树状层次结构。文件名 ./ 指当前目录，即包含所列文件的目录。文件名 ../ 指父目录，即包含当前目录文件名的目录。这两个文件名的目录条目用于将目录链接在一起，允许将一个目录放置在另一个目录“内部”。

操作系统管理目录的方式与管理文件的方式大致相同。它维护包含目录文件名列表以及每个文件名附加数据的表。可以使用 opendir()、readdir() 和 closedir() 函数访问这些表。例如，考虑以下代码：

```
#include <stdio.h>
#include <dirent.h>

int main(int argc, char *argv[])
{
	DIR *directory; /* the directory */
	struct dirent *entry; /* each entry */
	directory=opendir(".");
	if (directory == NULL)
	{
		printf("Unable to open directory .\n");
		exit(0);
	}
	while (1)
	{
		entry=readdir(directory);
		if (entry == NULL)
			break;
		printf("%s\n",entry->d_name);
	}
	closedir(directory);
}
```

此程序打开当前工作目录“.”并读取其所有目录条目，打印每个条目的文件名。如果此代码存储在名为 ls1.c 的文件中，则在与上面示例相同的目录中编译和执行它会产生以下输出：

