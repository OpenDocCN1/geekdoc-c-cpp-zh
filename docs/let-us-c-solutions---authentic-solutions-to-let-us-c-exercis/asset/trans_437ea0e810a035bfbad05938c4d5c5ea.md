

## 周期测试 II

### [A] 填空题：[5分，每题1分]

- (1) & 和 * 是指针运算符。
- (2) 指针是变量，用于存储其他变量的地址。
- (3) & 被称为“取地址”运算符。
- (4) 用于为复杂公式赋予便捷名称的预处理指令称为宏展开。
- (5) 对于引用调用，应将变量的地址传递给被调用函数。

### [B] 判断正误：[5分，每题1分]

- (1) 一个函数一次可以返回多个值。错误
- (2) 每次调用函数时都会创建一组新的变量。正确
- (3) 所有类型的指针长度均为4字节。正确
- (4) 任何函数都可以变成递归函数。错误
- (5) 正确的构建顺序是预处理 – 编译 – 汇编 – 链接。正确

### [C] 回答以下问题：[10分，每题2分]

- (1) 为什么要将函数地址存储在栈中？
  为了在被调用函数执行完毕后，能够返回到函数被调用的同一位置。

- (2) 如何决定变量应按值传递还是按引用传递？
  如果希望传递的变量的值在被调用函数中不发生变化，则使用按值传递。
  如果希望传递的变量的值在被调用函数中发生变化，则使用按引用传递。

- (3) 指针的大小不取决于其中存储的是谁的地址。请证明。
  指针包含地址。任何地址长度均为4字节。因此，指针中保存的是谁的地址并不重要，指针始终保持4字节长。

- (4) 在C语言中可以创建哪些不同类型的整型变量？在printf()中每种类型使用哪个格式说明符？
  - signed short int - %hd
  - unsigned short int - %hu
  - signed int - %d
  - unsigned - %u
  - signed long int - %ld
  - unsigned long int - %lu
  - signed long long int - %ld
  - unsigned long long int - %llu

- (5) 递归调用应始终受if语句控制。为什么？请用示例说明。
  如果递归调用未受if语句控制，函数将陷入无限循环。
  ```c
  void fun()
  {
      static int count = 0 ;
      count++ ;
      if ( count <= 5 )
      {
          printf ( "%d\n", count ) ;
          fun() ;
      }
      else
      return ;
  }
  ```

### [D] 回答以下问题：[20分，每题5分]

- (1) 定义一个函数，接收4个整数并返回这些整数的和、积和平均值。
  ```c
  #include <stdio.h>
  void calc ( int *, int *, float * ) ;
  int main( )
  {
      int sum, prod ;
      float avg ;
      calc ( &sum, &prod, &avg ) ;
      printf ( "%d %d %f\n", sum, prod, avg ) ;
      return 0 ;
  }
  void calc ( int *sum, int *prod, float *avg )
  {
      int n1, n2, n3, n4 ;
      printf ( "\n Enter four numbers : " ) ;
      scanf ( "%d%d%d%d", &n1, &n2, &n3, &n4 ) ;
      *sum = n1 + n2 + n3 + n4 ;
      *prod = n1 * n2 * n3 * n4 ;
      *avg = *sum / 4.0f ;
  }
  ```

- (2) 定义一个递归函数，打印从main()调用时接收到的数字的质因数。
  ```c
  #include <stdio.h>
  void factor ( int ) ;
  int main( )
  {
      int num ;
      printf ( "\n Enter a number : " ) ;
      scanf ( "%d", &num ) ;
      printf ( "\n Prime Factors are : " ) ;
      factor ( num ) ;
      return 0 ;
  }
  void factor( int n )
  {
      static int i = 2 ;
      if ( i <= n )
      {
          if ( n % i == 0 )
          {
              printf( "%d ", i ) ;
              n = n / i ;
          }
          else
          i++ ;
          factor ( n ) ;
      }
      return ;
  }
  ```

- (3) 定义用于计算圆面积、圆周长、圆锥体积和球体积的宏。
  ```c
  #include <stdio.h>
  #define PI 3.14f
  #define ACI( r ) ( PI * r * r )
  #define CCI( r ) ( 2 * PI * r )
  #define VCO( r ) ( ( 1.0f / 3 ) * PI * r * r * r )
  #define VCYL( r ) ( ( 4.0f / 3 ) * PI * r * r * r )
  int main( )
  {
      float r, a_ci, c_ci, v_co, v_cyl ;
      printf( "\n Enter the value of r :\n" ) ;
      scanf( "%f", &r ) ;
      a_ci = ACI ( r ) ;
      c_ci = CCI ( r ) ;
      printf( "\n Area of circle : %f", a_ci ) ;
      printf ( "\n Circumference of circle : %f", c_ci ) ;
      v_co = VCO ( r ) ;
      v_cyl = VCYL ( r ) ;
      printf ( "\n Volume of cone : %f", v_co ) ;
      printf ( "\n Volume of cylinder : %f", v_cyl ) ;
      return 0 ;
  }
  ```

- (4) 编写一个程序，打印所有字符型、整型和实型的大小。
  ```c
  #include <stdio.h>
  int main( )
  {
      char ch ;
      unsigned char dh ;
      printf ( "character = %d\n", sizeof ( ch ) ) ;
      printf ( "unsigned character = %d\n", sizeof ( dh ) ) ;
      short int a ;
      short unsigned int b ;
      int c ;
      long int d ;
      long unsigned int e ;
      printf ( "short signed integer = %d\n", sizeof ( a ) ) ;
      printf ( "short unsigned integer = %d\n", sizeof ( b ) ) ;
      printf ( "integer = %d\n", sizeof ( c ) ) ;
      printf ( "long signed integer = %d\n", sizeof ( d ) ) ;
      printf ( "long unsigned integer = %d\n", sizeof ( e ) ) ;
      float f ;
      double g ;
      long double h ;
      printf ( "float = %d\n", sizeof ( f ) ) ;
      printf ( "double = %d\n", sizeof ( g ) ) ;
      printf ( "long double = %d\n", sizeof ( h ) ) ;
      return 0 ;
  }
  ```

## 周期测试 III

### [A] 填空题：[5分，每题1分]

- (1) 提及数组名会产生数组的基地址。
- (2) C语言允许越过数组的下界和上界。
- (3) 数组的大小是数组中各个元素大小之和。
- (4) 数组元素始终从零开始计数。
- (5) 结构体通常是一组不同类型元素的集合。

### [B] 判断正误：[5分，每题1分]

- (1) 如果数组很大，其元素可能存储在非相邻位置。错误
- (2) 所有字符串都以'\0'结尾。正确
- (3) 使用#pragma pack可以控制结构体元素在内存中的布局。正确
- (4) 二维数组的元素在内存中以行和列的形式存储。错误
- (5) 三维数组是多个一维数组的集合。错误

### [C] 回答以下问题：[10分，每题2分]

- (1) 如果越界访问数组，可能会发生什么情况？
  在读取时越界访问数组，不会出错。但是，在向数组写入时越界访问，边界之外已存在的某些重要内容可能会被覆盖。有时这甚至会导致程序挂起。如果越界访问数组，编译器不会报错“下标越界”。边界检查始终是程序员的责任。

- (2) 何时倾向于使用结构体而非数组来存储相似元素？请用示例说明。
  当需要从函数返回一组相似元素时，倾向于使用结构体而非数组，因为尝试返回数组时只会返回其基地址。
  例如，如果要返回一个包含实部和虚部（均为浮点数）的复数，将它们放入结构体比放入数组更方便。

- (3) 字符串指针数组的局限性是什么？如何克服？
  如果要通过从键盘读取字符串并将其存入此数组，字符串指针数组并不十分方便。可以先使用malloc( )为字符串分配空间，然后将字符串的地址存入指针数组来克服。

- (4) 在二维数组a[4][4]中，为什么表达式a和*a会产生相同的基地址？
  数组名a本应给出基地址，因为a作为指向数组第0个元素的指针。二维数组是多个一维数组的集合。因此，当使用*a时，我们指的是第0个一维数组。而引用一维数组总是会产生其基地址，因此*a也给出基地址。

- (5) 如何为从键盘接收大小的浮点数组分配空间？
  ```c
  /* Method I */
  #include <stdio.h>
  #include <stdlib.h>
  int main( )
  {
      int sz ;
      float *fptr ;
      printf( "Enter size of the array : " ) ;
      scanf ( "%d", &sz ) ;
  ```

