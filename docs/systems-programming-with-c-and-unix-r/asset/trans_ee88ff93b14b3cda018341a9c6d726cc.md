

```text
ahover@video> gcc -o ls1 ls1.c
ahover@video> ls1
..
data.txt
fileseek.c
ls1
ls1.c
ahover@video>
```

opendir() 函数打开给定的目录表（也称为目录流）。readdir() 函数从目录表中读取一个条目。系统维护一个目录指针，在读取后自动推进到下一个目录条目。这种行为类似于文件指针在读取或写入文件字节后推进的方式。每个目录条目包含文件名以及其他组织信息，例如文件名是常规文件还是目录。最后，closedir() 函数用于关闭对目录的访问。

## 5.5 设备

Unix 的一个妙处在于，连接到计算系统的任何外围设备、设备或硬件都可以像访问文件一样进行访问。这一概念通常称为“基于文件的 I/O”。与设备的 I/O 事务的处理方式与与文件的 I/O 事务类似。两者都使用流和缓冲区，并且都使用相同的 I/O 函数。

以下示例展示了如何使用 fopen() 通过设备文件名 /dev/pts/1 与终端显示建立 I/O 连接：

```c
#include <stdio.h>
main()
{
FILE *fpt;
fpt=fopen("/dev/pts/1", "w");
fprintf(fpt,"Hello terminal.");
fclose(fpt);
}
```

假设代码存储在名为 fopen-term.c 的文件中，则编译和执行它将产生以下结果：

```text
ahover@video> gcc -o fopen-term fopen-term.c
ahover@video> fopen-term
Hello terminal.
ahover@video>
```

终端显示的确切名称取决于系统以及当前运行的终端数量。要确定终端显示的名称，可以在提示符下运行 tty 程序。例如：

```text
ahover@video> tty
/dev/pts/1
ahover@video>
```

可以使用发现的终端显示名称相应地修改上述示例。

以下示例展示了如何使用 fopen() 通过设备文件名 /dev/psaux 与鼠标建立 I/O 连接：

```c
#include <stdio.h>
main()
{
FILE *fpt;
int c,buf[4];

fpt=fopen("/dev/psaux","r");
while (1)
{
c=fread(buf,4,1,fpt);
printf("Read %d bytes: %d\n",c,buf[0]);
}
fclose(fpt);
}
```

假设代码存储在名为 fopen-mouse.c 的文件中，则编译和执行它将产生类似以下的结果：

```text
root@video> gcc -o fopen-mouse fopen-mouse.c
root@video> fopen-mouse
Read 1 bytes: 65537
Read 1 bytes: 130856
Read 1 bytes: 65064
Read 1 bytes: 130856
Read 1 bytes: 130600
... [CTRL-C] ...
root@video>
```

运行此示例需要一些小心。首先，鼠标的确切名称可能因系统而异；常见的做法是将文件名 /dev/mouse 链接到实际用于鼠标的设备文件名。其次，用户通常必须是 root 才能运行该程序。鼠标设备文件名通常会设置文件权限，以便只有 root 用户可以访问它。最后，用户必须移动鼠标才能看到类似上面所示的输出。每次单击鼠标按钮或移动鼠标时，都应该出现一串字节。本示例的目的不是解码或理解字节值，而只是演示如何与鼠标建立流连接。

目录 /dev 通常用于存储计算系统可能想要访问的所有设备的文件名。该目录中通常有成千上万个文件名。其中许多只是预留的，以防特定设备连接到计算系统，此时可以通过其相关设备文件名访问它。有时，单个设备可能有多个关联的设备文件名，每个文件名提供对设备不同部分的访问。例如，常见的做法是通过文件名 /dev/hda 访问硬盘，并通过文件名 /dev/hda1、/dev/hda2 等访问其各个分区。

### 5.5.1 设备驱动程序

设备驱动程序是一组用于访问设备的函数。这些函数包括 open()、close()、read()、write()、seek() 以及少数其他函数的自定义版本。当通过设备文件名访问特定设备时，将执行与该设备关联的函数。

确定执行哪些函数由称为主设备号的东西控制。特定设备文件名的主设备号可以通过查看给定文件名的完整文件信息来查看。例如：

```text
ahover@video> ls -l /dev/hda
brw-rw---- root disk 3, 0 Aug 30 2001 /dev/hda
ahover@video> ls -l /dev/psaux
crw------- root root 10, 1 May 27 14:58 /dev/psaux
ahover@video>
```

对于这些文件名，请注意，通常用于报告文件大小的中间列显示的内容不同。对于文件 /dev/hda，文件列表的一部分报告 "3, 0"，而对于文件 /dev/psaux，文件列表的一部分报告 "10, 1"。对于每个数字对，第一个数字是主设备号。它告诉操作系统使用哪一组设备驱动程序函数来访问设备。当设备驱动程序引入系统时（无论是在内核编译期间，还是作为动态加载的模块，类似于“即插即用”的概念），它必须注册一个主设备号。正是通过这种机制，程序才能使用设备文件名来访问与设备交互的适当函数。

每个数字对中的第二个数字是次要设备号。它用于为使用相同设备驱动程序函数的多个设备文件名提供唯一 ID。例如，系统可能连接了多个相同类型的硬盘。为了允许访问这两个硬盘，每个驱动器将使用不同的设备文件名，具有相同的主设备号但不同的次要设备号。

设备驱动程序看起来可能很复杂，直到程序员对它们有所熟悉为止。本章的意图是提供对 I/O 工作原理的一般理解，包括与设备的 I/O。在此背景下，最重要的是要记住，设备的访问方式与文件一样，而设备驱动程序只不过是针对每个设备定制的一组函数。如需进一步讨论，有兴趣的读者可参考优秀的书籍《Linux 设备驱动程序》第 3 版，作者 J. Corbet、A. Rubini 和 G. Kroah-Hartman，O’Reilly，2005。

## 问题与练习

- 1. 写出以下代码生成的 out.txt 文件内容。给出具体的字节值。执行结束时文件将包含多少总字节？

```c
#include <stdio.h>
main()
{
 FILE *fpt;
 int x;

 fpt=fopen("out.txt", "w");
 for (x=0; x<15; x+=2)
 fprintf(fpt, "%2d ",x);
 fclose(fpt);
}
```

- 2. 写出以下代码生成的 out2 文件内容。给出字节或字节范围的具体值。相同变量的值先使用 fprintf() 写入，然后使用 fwrite() 写入。每个写入多少字节，哪个更高效？

```c
#include <stdio.h>
main()
{
    FILE *fpt;
    struct frog {
        float d;
        int x;
    } henry;
    henry.d=12.73;
    henry.x=81925;
    fpt=fopen("out2","w");
    fprintf(fpt,"%7.2f %7d\n",henry.d,henry.x);
    fwrite(&henry,sizeof(struct frog),1,fpt);
    fclose(fpt);
}
```

- 3. 写出以下代码的内存映射和文件内容，提供执行结束时的所有值。此程序产生的确切输出是什么？

```c
#include <stdio.h>
main()
{
    double testd;
    int testi;
    FILE *fpt;
    struct frog {
        double *x,y;
    };
    struct frog turtle,*apple,tv[3];
    testi=21;
    apple=&turtle;
    turtle.y=5.2;
    fpt=fopen("out3","w");
    fwrite(apple,sizeof(struct frog),1,fpt);
    fclose(fpt);
}
```

