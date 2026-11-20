

## 程序 # 15

### 编写一个格式化磁盘磁道的程序。

### 程序

```
#include <bios.h>
#include<iostream.h>
#include<conio.h>
void main()
{
int head = (0-15); //head number is from 0 to 15 in decimal
int track = (0-1023); //track/cylinder number is from 0 to 1023
//in decimal
int sector = (1-17); //sector number is from 1 to 17 in decimal
int nsects = 1; //number of sectors you want to format
//from 0 to 128
int drive = 0; //drive 0 for the first floppy drive, if we
//want to format floppy
int result;
char buffer[512];
//to check the status of the floppy either it is ready or not
result = biosdisk(4, drive, 0, 0, 0, 1, buffer);
if(!(result & 0x02))
cout<<"Drive A is Not Ready";
//Now to format the disk track
result = biosdisk(5, drive, head, track, sector, nsects, buffer);
if(result & 0x01) //check for bad command
cout<<"Bad command";
getch();
}
```

## 文件和文件夹管理

文件和文件夹管理是指如何使用计算机编程来处理文件和文件夹，以及如何对文件和文件夹执行不同的操作，例如创建文件或文件夹、删除文件或文件夹、重命名文件或文件夹等。文件和文件夹管理可以通过以下两种方法来执行：

- 使用 BIOS 函数
- 使用 C++ 内置函数

### 使用 BIOS 函数

intdos() 函数用于处理和执行文件和文件夹上的不同操作。intdos() 函数使用 DOS 中断执行 DOS 内部命令。该函数接受两个参数 inregs 和 outregs。inregs 指定输入寄存器值，outregs 指定寄存器值的输出。以下编程示例详细演示了此函数：

| 程序 # 16 |
| :--- |
| 编写一个在磁盘上创建目录（文件夹）的程序 |

### 程序

```
#include<dos.h>
#include<conio.h>
#include<iostream.h>
#include<stdio.h>
void main()
{
union REGS inregs, outregs;
char *dir_name;
inregs.h.ah = 57; //service number
clrscr();
cout<<"Enter Name for directory = ";
gets(dir_name);
inregs.x.dx = (unsigned int) dir_name;
intdos(&inregs, &outregs);
if(outregs.x.cflag == 0)
cout<<"Directory created";
getch();
}
```

### 程序 # 17

编写一个从磁盘删除目录（文件夹）的程序。

### 程序

```
//include header files here
void main()
{
union REGS inregs, outregs;
char *dir_name;
inregs.h.ah = 58; //service number
cout<<"Enter directory name = ";
gets(dir_name);
inregs.x.dx = (unsigned int) dir_name;
intdos(&inregs, &outregs);
if(outregs.x.cflag == 0)
cout<<"Directory successfully deleted";
}
```

### 程序 # 18

编写一个从磁盘删除文件的程序。

### 程序

```
//include header files here
void main()
{
union REGS inregs, outregs;
char *file_name;
inregs.h.ah = 65; //service number
cout<<"Enter file name with extension = ";
gets(file_name);
inregs.x.dx = (unsigned int) file_name;
intdos(&inregs, &outregs);
if(outregs.x.cflag == 0)
cout<<"File successfully deleted";
else
switch(outregs.x.ax)
{
case 2:
cout<<"File not found";
break;
case 3:
cout<<"Invalid file Path";
break;
case 5:
cout<<"Access denied";
break;
case 0x11:
cout<<"Invalid drive name";
}		//end of switch
}
```

### 使用 C++ 库函数

C++ 编程语言提供了各种内置库函数，用于处理和执行文件和文件夹上的不同操作。这些函数在头文件 IO.H 和 DIR.H 中声明。以下是这些头文件的详细信息：

### IO.H 头文件

IO 表示输入/输出。此头文件中的函数用于文件操作，例如文件创建、文件删除、文件读取和写入、更改大小和覆盖现有文件等。此头文件包含以下函数：

| 函数 | 描述 |
| :--- | :--- |
| access | 此函数用于检查文件是否存在于磁盘上。此函数还可以确定文件模式。如果文件存在，则此函数返回 0，否则返回 –1。以下是此函数的一般声明：<br>int access(const char *file_path, int mode);<br>此函数接受两个参数 *file_path 和 mode。参数 mode 具有以下常量值：<br>0：用于检查文件的存在性。<br>1：用于检查文件是否已执行。<br>2：用于写入权限。<br>4：用于读取权限。<br>6：用于读取和写入权限。 |
| chmod | 此函数用于设置文件的访问权限。以下是此函数的一般声明：<br>`int chmod(const char *file_path, int mode);`<br>此函数接受两个参数 *file_path 和 mode。第一个参数 *file_path 是一个常量指针字符变量，用于指定文件路径。第二个参数 mode 具有以下常量值：<br>S_IREAD：用于设置读取权限。<br>S_IWRITE：用于设置写入权限。<br>`S_IREAD | S_IWRITE`：用于设置读取和写入权限。<br>这些常量值在头文件“SYS\STAT.H”中定义。当函数 chmod() 成功执行时，则返回 0，否则返回 -1。 |
| chsize | 此函数用于更改文件的大小。它扩展或截断文件。当它扩展文件时，会追加一个空字符 \0，如果它截断文件，则文件结束指示符之后的所有数据将丢失。当此函数成功执行时，则返回 0，否则返回 -1。以下是此函数的一般声明：<br>`int chsize(int file_handle, long size);` |
| creat | 此函数用于在磁盘上创建文件。如果文件已存在于磁盘上，则它会覆盖现有文件。当此函数在磁盘上成功创建文件时，则返回文件句柄并将文件指针设置到文件开头。如果文件已存在，则将其大小重置为 0。在创建或更新文件时发生错误时，则返回 -1。以下是此函数的一般声明：<br>`int creat(const char *file_path, int mode);`<br>此函数接受两个参数 *file_path，用于指定要创建的文件的路径，以及第二个参数 mode，该参数采用“SYS\STAT.H”头文件的常量值。程序 # 19 详细演示了此函数。 |

### creatnew

此函数用于以二进制模式在磁盘上创建文件。如果文件已存在于磁盘上，则它会返回错误消息，因为此函数不能覆盖现有文件。当此函数成功创建文件时，则返回文件句柄，否则返回 –1。以下是此函数的一般声明：

```
int creatnew(const char *file_path, int file_nature);
```

此函数接受两个参数 *file_path 和 file_nature。第一个参数 *file_path 指定要在磁盘上创建的文件的路径，第二个参数 file_nature 指定要在磁盘上创建的文件的性质。第二个参数具有以下常量值：FA_RDONLY：用于创建只读文件。FA_HIDDEN：用于创建隐藏文件。FA_SYSTEM：用于创建系统文件。这些常量值在头文件“DOS.H”中声明。程序 # 19 详细演示了此函数。

| 函数 | 描述 |
| :--- | :--- |
| eof | 此函数用于检查文件指针是否位于文件末尾。如果文件指针位于文件末尾，则返回 1，否则返回 0。发生错误时，则返回 -1。以下是此函数的一般声明：<br>int eof(int file_handle); |
| filelength | 此函数用于确定文件的大小（以字节为单位）。执行此函数时，则以 long 类型返回文件的大小（以字节为单位）。发生错误时，则返回 -1。以下是此函数的一般声明：<br>long filelength(int file_handle); |
| open | 此函数用于从磁盘打开文件或创建新文件以进行读取和写入。当文件成功打开或创建时，此函数以整数形式返回文件基址，并将文件指针设置到文件开头，否则返回 -1 并设置错误号。以下是此函数的一般声明：<br>int open(const char *file_path, int access, unsigned mode);<br>此函数接受三个参数 *file_path、access 和 mode。第一个参数 *file_path 指定要从磁盘打开的文件的路径。第二个参数 access 指定访问模式。此参数采用在头文件“FCNTL.H”中声明的常量值。最后一个参数 mode 指定文件的模式。mode 参数采用在头文件“SYS\STAT.H”中声明的常量值。仅当 access 参数使用 O_CREAT 常量值时，才使用 mode 参数。FCNTL.H 头文件将在本章后面介绍。 |

