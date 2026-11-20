
- (b) 如果要通过键盘输入一个整数，应该使用哪个函数？
  - 1. scanf()
  - 2. gets()
  - 3. getche()
  - 4. getchar()

  答案：1. scanf()

- (c) printf() 函数的格式字符串可以包含以下哪项：
  - 1. 字符、格式说明符和转义序列
  - 2. 字符、整数和浮点数
  - 3. 字符串、整数和转义序列
  - 4. 引号、百分号和反斜杠字符

  答案：1. 字符、转换说明符和转义序列

- (d) printf() 函数中字段宽度说明符的用途是：
  - 1. 控制程序清单的页边距
  - 2. 指定数字的最大值
  - 3. 控制打印数字所用字体的大小
  - 4. 指定打印数字应使用多少列

  答案：4. 指定打印数字将使用多少列

- (e) 如果要正确对齐地显示以下输出，你会使用哪些格式说明符？

Discovery of India       Jawaharlal Nehru      425.50
My Experiments with Truth  Mahatma Gandhi      375.50
Sunny Days                 Sunil Gavaskar      95.50
One More Over              Erapalli Prasanna   85.00

  程序：
  ```c
  #include <stdio.h>
  int main( )
  {
   printf( "%-30s%-20s%-10.2f\n", "Discovery of India",
   "Jawaharlal Nehru", 425.50 ) ;
   printf( "%-30s%-20s%-10.2f\n", "My Experiments with Truth",
   "Mahatma Gandhi", 375.50 ) ;
   printf( "%-30s%-20s%-10.2f\n", "Sunny Days",
   "Sunil Gavaskar", 95.50 ) ;
   printf( "%-30s%-20s%-10.2f\n", "One More Over",
   "Erapalli Prasanna", 85.00 ) ;
   return 0 ;
  }
  ```

## 第十九章

### 文件输入/输出

### [A] 回答以下问题：

- (a) FILE 结构在哪个文件中定义？

  答案：stdio.h

- (b) 如果文件包含行“I am a boy\r\n”，则使用 fgets() 将此行读入数组 str[] 时，str[] 将包含什么？

  答案：I am a boy\r\n\0

- (c) 判断正误：
  - 1. 高级文件 I/O 函数的缺点是程序员必须管理文件缓冲区。答案：错误
  - 2. 如果以读取方式打开文件，则该文件必须存在。答案：正确
  - 3. 如果以写入方式打开的文件已存在，其内容将被覆盖。答案：正确
  - 4. 以追加模式打开文件时，文件必须存在。答案：错误

- (d) 以读取方式打开文件时，会执行以下哪些操作：
  - 1. 在磁盘上搜索文件是否存在。
  - 2. 将文件内容读入内存。
  - 3. 设置一个指向文件第一个字符的指针。
  - 4. 以上全部。

  答案：
  4. 以上全部

- (e) 以文本模式创建的文件，后续操作是否必须始终以文本模式打开？

  答案：
  是

### [B] 尝试回答以下问题：

- (a) 假设一个文件包含学生记录，每条记录包含学生的姓名和年龄。编写一个程序来读取这些记录，并按姓名排序后显示。

  程序：
  ```c
  #include <stdio.h>
  #include <string.h>
  int main( )
  {
  FILE *fp ;
  struct stud
  {
  char name[ 40 ] ;
  int age ;
  } ;
  struct stud s, stud[ 10 ], temp ;
  int n, j, k, ii ;
  fp = fopen ( "STUDENT.DAT", "rb" ) ;
  n = 0 ;
  while ( fread ( &s, sizeof ( s ), 1, fp ) == 1 )
  {
      stud[ n ] = s ;
      n++ ;
  }
  for ( j = 0 ; j < n - 1 ; j++ )
  {
      for ( k = j + 1 ; k < n ; k++ )
      {
          if ( strcmp ( stud[ j ].name, stud[ k ].name ) > 0 )
          {
              temp = stud[ j ] ;
              stud[ j ] = stud[ k ] ;
              stud[ k ] = temp ;
          }
      }
  }
  fclose ( fp ) ;
  for ( j = 0 ; j < n ; j++ )
      printf ( "Name: %s age: %d\n", stud[ j ].name, stud[ j ].age ) ;
  return 0 ;
  }
  ```

- (b) 编写一个程序，将一个文件的内容复制到另一个文件。在此过程中，将所有小写字符替换为其对应的大写字符。

  程序：
  ```c
  /* Program to copy one text file to another and replace all
  lowercase characters to uppercase */
  #include <stdio.h>
  #include <stdlib.h>
  #include <ctype.h> /* for prototypes of islower( ), toupper( ) */
  int main( )
  {
      FILE *fs, *ft ;
      char ch ;
      char source[ 67 ], target[ 67 ] ;
      puts ( "Enter source file name: " ) ;
      gets ( source ) ;
      puts ( "Enter target file name. " ) ;
      gets ( target ) ;
      fs = fopen ( source, "r" ) ;
      if ( fs == NULL )
      {
          puts ( "Unable to open source file" ) ;
          exit ( 0 ) ;
      }
      ft = fopen ( target, "w" ) ;
      if ( ft == NULL )
      {
          fclose ( fs ) ;
          puts ( "Unable to open target file" ) ;
          exit ( 0 ) ;
      }
      while ( ( ch = fgetc ( fs ) ) != EOF )
      {
          if ( islower ( ch ) )
              fputc ( toupper ( ch ), ft ) ;
          else
              fputc ( ch, ft ) ;
      }
      printf ( "\nFile copied!\n" ) ;
      fclose ( fs ) ;
      fclose ( ft ) ;
      return 0 ;
  }
  ```

- (c) 编写一个程序，从两个文件中交替合并行，并将结果写入新文件。如果一个文件的行数少于另一个文件，则较大文件的剩余行应直接复制到目标文件中。

  程序：
  ```c
  /* Copy the contents of two files alternatively in a new text file */
  #include <stdio.h>
  #include <string.h>
  int main( )
  {
      FILE *fs1, *fs2, *ft ;
      char str1[ 80 ], str2[ 80 ] ;
      char source1[ 67 ], source2[ 67 ], target[ 67 ] ;
      char *ptrch, newl = '\n' ;
      int flag = 0 ;
      puts ( "Enter source1 file name : " ) ;
      gets ( source1 ) ;
      puts ( "Enter source2 file name : " ) ;
      gets ( source2 ) ;
      puts ( "Enter target file name : " ) ;
      gets ( target ) ;
      fs1 = fopen ( source1, "r" ) ;
      if ( fs1 == NULL )
      {
          puts ( "Unable to open source1" ) ;
          exit ( 0 ) ;
      }
      fs2 = fopen ( source2, "r" ) ;
      if ( fs2 == NULL )
      {
          puts ( "Unable to open source2" ) ;
          fclose ( fs2 ) ;
          exit ( 0 ) ;
      }
      ft = fopen ( target, "w+" ) ;
      if ( ft == NULL )
      {
          fclose ( fs1 ) ;
          fclose ( fs2 ) ;
          puts ( "Unable to create target file" ) ;
          exit ( 0 ) ;
      }
      /* read the source files and copy the strings alternately */
      /* read till the eof of any one of the files is reached */
      while ( fgets ( str1, 79, fs1 ) != NULL )
      {
          ptrch = strchr ( str1, newl ) ;
          fputs ( str1, ft ) ;
          if ( !ptrch )
              fputs ( "\n", ft ) ;
          if ( fgets ( str2, 79, fs2 ) != NULL )
          {
              fputs ( str2, ft ) ;
              ptrch = strchr ( str2, newl ) ;
              flag = 1 ;
              if ( !ptrch )
                  fputs ( "\n", ft ) ;
          }
          else
              fputs ( "\n", ft ) ;
      }
      /* copy the contents of the file whose eof is not reached */
      if ( flag == 1 )
      {
          while ( fgets ( str2, 79, fs2 ) != NULL )
          {
              ptrch = strchr ( str2, newl ) ;
              fputs ( str2, ft ) ;
              if ( ptrch )
                  fputs ( "\n", ft ) ;
          }
      }
      printf ( "\nCopying files completed!!\n" ) ;
      fclose ( fs1 ) ;
      fclose ( fs2 ) ;
      fclose ( ft ) ;
      return 0 ;
  }
  ```

- (d) 编写一个程序，使用以下方法对文件进行加密/解密：

  - (1) 偏移密码：在偏移密码中，源文件中的每个字符都与一个固定值进行偏移，然后写入目标文件。

    例如，如果从源文件读取的字符是 'A'，则通过将 'A' 偏移一个固定值（例如 128）将其转换为新字符，然后将新字符写入目标文件。

    程序：
    ```c
    /* Encrypt / Decrypt a file using offset cipher */
    #include <stdio.h>
    FILE *fs, *ft ;
    void code ( ) ;
    void decode ( ) ;
    int main ( int argc, char *argv[ ] )
    {
        if ( argc != 4 )
        {
            puts ( "Improper usage. Correct usage is:\n" ) ;
            puts ( "CH161GF1 <source file> <target file> <C/D>\n" ) ;
            exit ( 1 ) ;
        }

        fs = fopen ( argv[ 1 ], "r" ) ;
        if ( fs == NULL )
        {
            printf ( "Cannot open source file\n" ) ;
            puts ( argv[ 1 ] ) ;
            exit ( 2 ) ;
        }

        ft = fopen ( argv[ 2 ], "w" ) ;
        if ( ft == NULL )
        {
            puts ( "Cannot open target file\n" ) ;
            puts ( argv[ 2 ] ) ;
            fclose ( fs ) ;
            exit ( 3 ) ;
        }

        if ( *argv[ 3 ] == 'c' || *argv[ 3 ] == 'C' )
            code ( ) ;
        else
        {
            decode ( ) ;
            fclose ( fs ) ;
            fclose ( ft ) ;
            printf ( "Mission Accomplished\n" ) ;
            return 0 ;
        }
    }

    void code ( )
    {
        int ch ;
        while ( ( ch = getc ( fs ) != EOF )
        {
    ```
