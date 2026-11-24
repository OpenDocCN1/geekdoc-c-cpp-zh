
## 5.2.3 读写二进制文件

函数 fread() 和 fwrite() 分别用于在二进制文件的情况下从磁盘文件读取和写入。

### 5.2.3.1 写入二进制文件

要写入二进制文件，需要使用 fwrite() 函数。该函数接受四个参数：

- 1. 要写入磁盘的数据地址
- 2. 要写入磁盘的数据大小
- 3. 此类数据的数量
- 4. 指向要写入的文件的指针

### 语法如下：

```
fwrite(addressData, sizeData, numbersData, pointerToFile);
```

### 示例 31：演示写入二进制文件

```
#include <stdio.h>
struct threeNum
{
   int n1, n2, n3;
};
int main()
{
   int n;
   struct threeNum num;
   FILE *fptr;
   if ((fptr = fopen("ece5.dat","wb")) == NULL)
   {
      printf("Error! opening file");
   }
   for(n = 1; n < 5; n++)
   {
      num.n1 = n;
      num.n2 = 5*n;
      num.n3 = 5*n + n;
      fwrite(&num, sizeof(struct threeNum), 1, fptr);
   }
   fclose(fptr);
   return 0;
}
```

### 输出

将创建一个 ece5.dat 文件并存储以下内容

```
n1: 1 n2: 5 n3: 6 n1: 2 n2: 10 n3: 12 n1: 3 n2: 15 n3: 18 n1: 4 n2: 20 n3: 24
```

### 5.2.3.2 从二进制文件读取

函数 fread() 也接受与上面 fwrite() 函数类似的 4 个参数。

### 语法如下：

```
fread(addressData, sizeData, numbersData, pointerToFile)
```

### 示例 32：演示从二进制文件读取

```
#include <stdio.h>
struct threeNum
{
int n1, n2, n3;
};
int main()
{
int n;
struct threeNum num;
FILE *fptr;
if ((fptr = fopen("ece5.dat","rb")) == NULL)
{
printf("Error! opening file");
}
for(n = 1; n < 5; n++)
{
fread(&num, sizeof(struct threeNum), 1, fptr);
printf("n1: %d\t n2: %d\t n3: %d\n", num.n1, num.n2, num.n3);
}
fclose(fptr);
return 0;
}
```

### 输出

```
n1: 1 n2: 5 n3: 6
n1: 2 n2: 10 n3: 12
n1: 3 n2: 15 n3: 18
n1: 4 n2: 20 n3: 24
```

### 5.2.3.3 追加到二进制文件

### 示例 33：演示追加到二进制文件

```
#include <stdio.h>
struct threeNum
{
   int n1, n2, n3;
};

int main()
{
   int n;
   struct threeNum num;
   FILE *fptr;

/* Printing the values before appending */
printf("Display the values Before Appending\n");
fptr = fopen("ece1.dat","rb");
for(n = 1; n < 5; n++)
{
   fread(&num, sizeof(struct threeNum), 1, fptr);
   printf("n1: %d\t n2: %d\t n3: %d\n", num.n1, num.n2, num.n3);
}
fclose(fptr);

/* Appending the values to the file */
fptr = fopen("ece1.dat","ab");
for(n = 5; n < 10; n++)
{
   num.n1 = n;
   num.n2 = 5 * n;
   num.n3 = 5 * n + n;
   fwrite(&num, sizeof(struct threeNum), 1, fptr);
}
fclose(fptr);
// Printing the values after appending
printf("Display the values After Appending\n");
fptr = fopen("ece1.dat","rb");
for(n = 1; n < 10; n++)
{
fread(&num, sizeof(struct threeNum), 1, fptr);
printf("n1: %d\t n2: %d\t n3: %d\n", num.n1, num.n2, num.n3);
}
fclose(fptr);
return 0;
}
```

### 输出

```
Display the values Before Appending
n1: 1 n2: 5 n3: 6
n1: 2 n2: 10 n3: 12
n1: 3 n2: 15 n3: 18
n1: 4 n2: 20 n3: 24
Display the values After Appending
n1: 1 n2: 5 n3: 6
n1: 2 n2: 10 n3: 12
n1: 3 n2: 15 n3: 18
n1: 4 n2: 20 n3: 24
n1: 5 n2: 25 n3: 30
n1: 6 n2: 30 n3: 36
n1: 7 n2: 35 n3: 42
n1: 8 n2: 40 n3: 48
n1: 9 n2: 45 n3: 54
```

## 5.3 文件的顺序访问和随机访问

### 5.3.1 什么是顺序访问？

对数据文件的顺序访问是指计算机系统按顺序读取或写入文件中的信息，从文件开头开始，逐步进行。

注意：之前主题中讨论的文件访问类型是顺序访问。

### 5.3.2 什么是随机访问？

对文件的随机访问是指计算机系统可以在数据文件的任何位置读取或写入信息。这种操作也称为“直接访问”，因为计算机系统知道数据存储在哪里（使用索引），因此可以“直接”访问并读取数据。

### 5.3.3 顺序访问和随机访问文件的优势

当您始终按相同顺序访问信息时，顺序访问具有优势。此外，它比随机访问更快。

另一方面，随机访问文件的优势在于您可以搜索其中的内容并更轻松地找到所需数据（例如使用索引）。

### 5.3.4 随机访问/直接访问文件

通常，我们从文件开头到文件结尾逐字符或逐条记录地访问文件中的数据，这称为顺序访问。如果文件大小较小，这需要合理的时间，但如果文件有数千条记录，此过程将花费显著更长的时间，这是不可接受的。

例如，假设一个文件有 10000 条记录，我们需要获取第 7999 条记录，如果使用顺序访问，则必须遍历 7998 条记录才能获取所需记录。

可以通过直接从所需位置访问记录来克服这一问题。

可以分两步完成：

- I. 使用 fseek() 将文件活动指针发送到所需位置。
- II. 然后使用 fread() 读取记录，如我们在上一节中所学。

### 5.3.5 C fseek() 函数

fseek() 函数用于将文件指针设置到指定的偏移量。它用于在所需位置将数据写入文件。

### 语法如下：

```
fseek(FILE *stream, long int offset, int whence)
```

fseek() 函数中用于 whence 的 3 个常量如下：

| 偏移基准 | 含义 |
| :--- | :--- |
| SEEK_SET | 从文件开头开始偏移。 |
| SEEK_END | 从文件末尾开始偏移。 |
| SEEK_CUR | 从文件中光标的当前位置开始偏移。 |

### 示例 34：二进制文件

```
#include <stdio.h>
struct threeNum
{
   int n1, n2, n3;
};

int main()
{
   int n;

   struct threeNum num;

   FILE *fptr;

   if ((fptr = fopen("e:\\c1.dat","rb")) == NULL)
   {
      printf("Error! opening file");
   }

   // Moves the cursor to the end of the file
   fseek(fptr, sizeof(struct threeNum), SEEK_END);

   for(n = 1; n < 10; ++n)
   {
      fread(&num, sizeof(struct threeNum), 1, fptr);
      printf("n1: %d\t n2: %d\t n3: %d\n", num.n1, num.n2, num.n3);
      fseek(fptr, -2*sizeof(struct threeNum), SEEK_CUR);
   }

   fclose(fptr);

   return 0;
}
```

### 输出

```
n1: 9 n2: 45 n3: 54
n1: 8 n2: 40 n3: 48
n1: 7 n2: 35 n3: 42
n1: 6 n2: 30 n3: 36
n1: 5 n2: 25 n3: 30
n1: 4 n2: 20 n3: 24
n1: 3 n2: 15 n3: 18
n1: 2 n2: 10 n3: 12
n1: 1 n2: 5 n3: 6
```

### 示例 35：文本文件

```
#include <stdio.h>
int main()
{
 FILE *fp;
 char ch[100];
 fp = fopen("myfile.txt","w+");// Creating a file +
 fputs("Welcome to SBCE ", fp);
 fseek( fp,11, SEEK_SET );
 fputs("Department of ECE ", fp);
 fclose(fp);
//opening the file after modification
 fp = fopen("myfile.txt", "r");
 printf("The file's Content: ");
 printf("%s",fgets(ch,100,fp));
 printf("\n");
 fclose(fp);
 return 0;
}
```

### 输出

```
The file's Content: Welcome to Department of ECE
```

### 5.3.6 C rewind() 函数

rewind() 函数将文件指针设置在流的开头。如果需要多次使用流，这很有用。

### 语法如下：

```
void rewind(FILE *stream)
```

### 示例 36：演示 rewind() 函数

```
#include<stdio.h>
int main()
{
FILE *fp;
char ch[100];
fp=fopen("ece.txt","r");
printf("%s",fgets(ch,100,fp));
rewind(fp); /* moves the file pointer at beginning of the file */
printf("%s",fgets(ch,100,fp));
fclose(fp);
return 0;
}
```

### 输出

```
Welcome to department of ECE.
Welcome to department of ECE.
```

### 5.3.7 C ftell() 函数

ftell() 函数返回指定流的当前文件位置。我们可以使用 ftell() 函数在将文件指针移动到文件末尾后获取文件的总大小。可以使用 SEEK_END 常量将文件指针移动到文件末尾。

### 语法如下：

```
long int ftell(FILE *stream)
```

### 示例 37：演示 ftell() 函数

```
#include <stdio.h>
int main ()
{
FILE *fp;
int length;
```
