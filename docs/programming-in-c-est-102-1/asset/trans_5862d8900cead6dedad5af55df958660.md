

```
fp = fopen("ece.txt", "r");
fseek(fp, 0, SEEK_END);
length = ftell(fp);
fclose(fp);
printf("Size of file: %d bytes\n", length);
return 0;
}
```

输出

```
Size of file: 31 bytes
```

## 5.3.8 C feof() 函数

C 库函数 int feof(FILE *stream) 用于测试给定流的文件结束指示符。

语法如下：

```
int feof(FILE *stream)
```

### 示例 38：演示 feof() 函数

```
#include <stdio.h>
int main() {
   FILE *fp;
   int c;
   fp = fopen("ece.txt", "r");
   while (1) {
      c = fgetc(fp);
      if (feof(fp)) {
         break;
      }
      printf("%c", c);
   }
   fclose(fp);
   return 0;
}
```

## 输出

```
Welcome to department of ECE.
```

## 5.3.9 涵盖指针和文件的简单程序

### 示例 1：将一个文件的内容复制到另一个文件的 C 程序

```
#include <stdio.h>
#include <stdlib.h> // For exit()
int main()
{
 FILE *fptr1, *fptr2;
 char filename1[100], filename2[100], ch;
 // Open one file for reading
 printf("Enter the file name to open for reading\n");
 scanf("%s", filename1);
 fptr1 = fopen(filename1, "r");
 // Open another file for writing
 printf("Enter the file name to open for writing\n");
 scanf("%s", filename2);
 fptr2 = fopen(filename2, "w");
 if ((fptr1 == NULL) || (fptr2 == NULL))
 {
 printf("Cannot open one of the files\n");
 exit(1);
 }
 // copy contents from file1 to file2
 while ((ch = fgetc(fptr1)) != EOF)
 {
 fputc(ch, fptr2);
 }
 printf("\n Contents copied from %s to %s\n", filename1, filename2);
 fclose(fptr1);
 fclose(fptr2);
 return 0;
}
```

## 输出

```
Enter the file name to open for reading
ece.txt
Enter the file name to open for writing
ece4.txt
Contents copied from ece.txt to ece4.txt
```

### 示例 2：将两个文件的内容合并到第三个文件的 C 程序

```
#include <stdio.h>
#include <stdlib.h>
int main()
{
FILE *fptr1, *fptr2, *fptr3;
char filename1[100], filename2[100], filename3[100], ch;
// Open two files to be merged
printf("Enter the file1 name to open for reading: ");
scanf("%s", filename1);
fptr1 = fopen(filename1, "r");
printf("Enter the file2 name to open for reading: ");
scanf("%s", filename2);
fptr2 = fopen(filename2, "r");
// Open file to store the result
printf("Enter the file3 name to copy the merged content of both files: ");
scanf("%s", filename3);
fptr3 = fopen(filename3, "w");
// Check for file existence
if (fptr1 == NULL || fptr2 == NULL || fptr3 == NULL)
{
printf("Could not open files");
exit(1);
}
// Copy contents of first file to Third file
while ((ch = fgetc(fptr1)) != EOF)
{
fputc(ch, fptr3);
}
// Copy contents of second file to Third file
while ((ch = fgetc(fptr2)) != EOF)
{
    fputc(ch, fptr3);
}
printf("Merged %s and %s content into %s\n", filename1, filename2, filename3);
fclose(fptr1);
fclose(fptr2);
fclose(fptr3);
return 0;
}
```

## 输出

```
Enter the file1 name to open for reading: ecc.txt
Enter the file2 name to open for reading: ecc1.txt
Enter the file3 name to copy the merged content of both files: ecc2.txt
Merged ecc.txt and ecc1.txt content into ecc2.txt
```

### 示例 3：删除现有文件的 C 程序

```
#include <stdio.h>
int main()
{
    char filename[100];
    printf("Enter the file name to delete: ");
    scanf("%s", filename);
    if (remove(filename) == 0)
        printf("Deleted file %s successfully\n", filename);
    else
        printf("Unable to delete the file %s\n", filename);
    return 0;
}
```

## 输出

```
Enter the file name to delete: ecc3.txt
Deleted file ecc3.txt successfully
Enter the file name to delete: ecc7.txt
Unable to delete the file ecc7.txt
```

### 示例 4：检查给定文件中行数的 C 程序

```
#include <stdio.h>
int main()
{
 FILE *fptr;
 int numlines = 0;
 char filename[100], ch;
 printf("Enter file name to check: ");
 scanf("%s", filename);
 fptr = fopen(filename, "r");
 while ((ch = getc(fptr)) != EOF)
 {
 // Count whenever ch is '\n' (new line) is encountered
 if (ch == '\n')
 {
 // increment variable numlines by 1
 numlines = numlines + 1;
 }
 }
 fclose(fptr);
 printf("There are %d lines in file %s\n", numlines, filename);
 return 0;
}
```

## 输出

```
Enter file name to check: ece2.txt
There are 5 lines in file ece2.txt
```

### 示例 5：从文本文件中删除特定行的 C 程序

```
#include <stdio.h>
int main()
{
 FILE *fptr1, *fptr2;
 char filename[100];
 char ch;
 int deleteline, numline = 1;
 // asks user for file name
 printf("Enter file name: ");
 scanf("%s", filename);
 // open file in read mode
 fptr1 = fopen(filename, "r");
 // until the last character of file is obtained
 while ((ch = getc(fptr1)) != EOF)
 {
     printf("%c", ch);
 }
 // take fptr1 to start point
 rewind(fptr1);
 fptr2 = fopen("copy.c", "w");
 printf("\n Enter the line number to be deleted:");
 scanf("%d", &deleteline);
 // open new file in write mode
 while ((ch = getc(fptr1)) != EOF)
 {
     if (ch == '\n')
     {
         numline = numline + 1;
     }
     // except the line to be deleted
     if (numline != deleteline)
     {
         // copy all lines in file copy.c
         putc(ch, fptr2);
     }
 }
 fclose(fptr1);
 fclose(fptr2);
 // remove original file
 remove(filename);
 // rename the file copy.c to original name
 rename("copy.c", filename);
 // Now print the content of file after deletion
 printf("\nThe contents of file after being modified are as follows:\n");
 fptr1 = fopen(filename, "r");
 while ((ch = getc(fptr1)) != EOF)
 {
     printf("%c", ch);
 }
 fclose(fptr1);
 return 0;
}
```

## 输出

```
Enter file name: ece2.txt
Plastic bags are a major cause of environmental pollution.
Plastic as a substance is non-biodegradable and thus remain in the environment for hundreds of years.
It has become very essential to ban plastic bags before they ruin our planet completely.
Many countries around the globe have either put a ban on the plastic bag or levy tax on it.
However, the problem hasn't been solved completely because the implementation of these measures hasn't been as successful.
Enter the line number to be deleted: 3
The contents of file after being modified are as follows:
Plastic bags are a major cause of environmental pollution.
Plastic as a substance is non-biodegradable and thus remain in the environment for hundreds of years.
Many countries around the globe have either put a ban on the plastic bag or levy tax on it.
However, the problem hasn't been solved completely because the implementation of these measures hasn't been as successful
```

### 示例 6：统计给定文本文件中元音字母、数字、特殊符号和辅音字母数量的 C 程序

```
#include <stdio.h>
int main()
{
 char ch, filename[100], vowels = 0, numbers = 0, specialsymb = 0;
 FILE *fptr;
 printf("Enter the File name: ");
 scanf("%s", filename);
 fptr = fopen(filename, "r");
 printf("Reading the content of [%s]\n", filename);
 while ((ch = fgetc(fptr)) != EOF)
 {
     if (ch == 'a' || ch == 'A' || ch == 'e' || ch == 'E' || ch == 'i' || ch == 'I' || ch == 'o' || ch == 'O' ||
         ch == 'u' || ch == 'U')
     {
         vowels++;
     }
     if (ch >= 48 && ch <= 57)
     {
         numbers++;
     }
     if ((ch >= 32 && ch <= 47) || (ch >= 58 && ch <= 64) || (ch >= 91 && ch <= 96) || (ch >= 123 && ch <= 127))
     {
         specialsymb++;
     }
     printf("%c", ch);
 }
 printf("\n\n");
 printf("NUMBER OF VOWELS: %hu\n", vowels);
 printf("\n");
 printf("NUMBER OF NUMBERS: %hu\n", numbers);
 printf("\n");
 printf("NUMBER OF SPECIAL SYMBOLS: %hu\n", specialsymb);
 fclose(fptr);
 return 0;
}
```

## 输出

```
Enter the File name: ece2.txt
Reading the content of [ece2.txt]
Plastic bags are a major cause of environmental pollution.
Plastic as a substance is non-biodegradable and thus remain in the environment for hundreds of years.
Many countries around the globe have either put a ban on the plastic bag or levy tax on it.
However, the problem hasn't been solved completely because the implementation of these measures hasn't been successful.
NUMBER OF VOWELS: 122
NUMBER OF NUMBERS: 0
NUMBER OF SPECIAL SYMBOLS: 65
```

本页故意留空

