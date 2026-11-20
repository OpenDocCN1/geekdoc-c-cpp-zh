

```
12 System.out.printf( "Math.ceil( -9.8 ) = %f%n", Math.ceil( -9.8 ) );
13 System.out.printf( "Math.cos( 0.0 ) = %f%n", Math.cos( 0.0 ) );
14 System.out.printf( "Math.exp( 1.0 ) = %f%n", Math.exp( 1.0 ) );
15 System.out.printf( "Math.exp( 2.0 ) = %f%n", Math.exp( 2.0 ) );
16 System.out.printf( "Math.floor( 9.2 ) = %f%n", Math.floor( 9.2 ) );
17 System.out.printf( "Math.floor( -9.8 ) = %f%n", Math.floor( -9.8 ) );
18 Math.floor( -9.8 ); // statement with no effect
19 System.out.printf( "Math.log( Math.E ) = %f%n", Math.log( Math.E ) );
20 Math.log( Math.E ); // statement with no effect
21 System.out.printf( "Math.log( Math.E * Math.E ) = %f%n",
22 Math.log( Math.E * Math.E ) );
23 System.out.printf( "Math.max( 2.3, 12.7 ) = %f%n",
24 Math.max( 2.3, 12.7 ) );
25 System.out.printf( "Math.min( -2.3, -12.7 ) = %f%n",
26 Math.min( -2.3, -12.7 ) );
27 System.out.printf( "Math.min( 2.3, 12.7 ) = %f%n",
28 Math.min( 2.3, 12.7 ) );
29 System.out.printf( "Math.pow( 2.0, -1.2 ) = %f%n",
30 Math.pow( 2.0, -1.2 ) );
31 System.out.printf( "Math.pow( 2.0, 7.0 ) = %f%n",
32 Math.pow( 2.0, 7.0 ) );
33 System.out.printf( "Math.pow( 9.0, 0.5 ) = %f%n",
34 Math.pow( 9.0, 0.5 ) );
35 System.out.printf( "Math.sin( 0.0 ) = %f%n", Math.sin( 0.0 ) );
36 System.out.printf( "Math.sqrt( 900.0 ) = %f%n", Math.sqrt( 900.0 ) );
37 System.out.printf( "Math.tan( 0.0 ) = %f%n", Math.tan( 0.0 ) );
38 } // end main
39
40 } // end class MathTest
```

```
Math.abs( 23.7 ) = 23.700000
Math.abs( 0.0 ) = 0.000000
Math.abs( -23.7 ) = 23.700000
Math.ceil( 9.2 ) = 10.000000
Math.cos( 0.0 ) = 1.000000
Math.exp( 1.0 ) = 2.718282
Math.exp( 2.0 ) = 7.389056
Math.floor( 9.2 ) = 9.000000
Math.floor( -9.8 ) = -10.000000
Math.log( Math.E ) = 1.000000
Math.max( 2.3, 12.7 ) = 12.700000
Math.max( 2.3, 12.7 ) = 12.700000
Math.min( -2.3, -12.7 ) = -2.300000
Math.min( 2.3, 12.7 ) = 2.300000
Math.min( -2.3, -12.7 ) = -12.700000
Math.pow( 2.0, 7.0 ) = 128.000000
Math.pow( 9.0, 0.5 ) = 3.000000
Math.sin( 0.0 ) = 0.000000
Math.sqrt( 900.0 ) = 30.000000
Math.tan( 0.0 ) = 0.000000
```

## 6.4

- a) double hypotenuse( double side1, double side2 )
- b) int smallest( int x, int y, int z )
- c) void instructions()
- d) float intoFloat( int number )

## 6.5

- a) 错误：方法 h 在方法 g 内部声明。
  修正：将 h 的声明移到 g 的声明之外。
- b) 错误：该方法应返回一个整数，但未返回。
  修正：删除变量 result，并将语句
return x + y;
放入方法中，或在方法体末尾添加以下语句：
- c) 错误：参数列表右括号后的分号不正确，且参数 a 不应在方法中重新声明。
  修正：删除参数列表右括号后的分号，并删除声明 float a；
- d) 错误：方法在不应返回值时返回了一个值。
  修正：将返回类型从 void 改为 int。

## 6.6 该解答程序计算球体的体积，使用用户输入的半径。

```
1 // Exercise 6.6: Sphere.java
2 // Calculate the volume of a sphere.
3 import java.util.Scanner;
4
5 public class Sphere
6 {
7 // obtain radius from user and display volume of sphere
8 public static void main( String[] args )
9 {
10 Scanner input = new Scanner( System.in );
11
12 System.out.print( "Enter radius of sphere: " );
13 double radius = input.nextDouble();
14
15 System.out.printf( "Volume is %f\n", sphereVolume( radius ) );
16 } // end method determineVolumeIs
17
18 // calculate and return sphere volume
19 public static double sphereVolume( double radius )
20 {
21 double volume = ( 4.0 / 3.0 ) * Math.PI * Math.pow( radius, 3 );
22 return volume;
23 } // end method sphereVolume
24 } // end class Sphere
```

输入球体半径 4
体积为 268.082573

## 练习

### 6.7 执行以下每条语句后，x 的值是多少？

- a) x = Math.abs( 7.5 );
- b) x = Math.floor( 7.5 );
- c) x = Math.abs( 0.0 );
- d) x = Math.ceil( 0.0 );
- e) x = Math.abs( -6.4 );
- f) x = Math.ceil( -6.4 );
- g) x = Math.ceil( -Math.abs( -8 + Math.floor( -5.5 ) ) );

### 6.8 (停车费)

停车场最低收费为 2.00 美元，可停车最多三小时。停车场对超过三小时的每个小时或其部分时间，每小时额外收取 0.50 美元。任何给定 24 小时期间的最高收费为 10.00 美元。假设没有一辆车一次停车超过 24 小时。编写一个应用程序，计算并显示昨天在停车场停车的每位客户的停车费。您应输入每位客户的停车时长。程序应显示当前客户的收费，并计算并显示昨天收据的运行总额。应使用 calculateCharges 方法来确定每位客户的收费。

### 6.9 (四舍五入数字)

Math.floor 可用于将值四舍五入到最接近的整数——例如，y = Math.floor( x + 0.5 )；

该语句将数字 x 读取到最接近的整数，并将结果赋值给 y。编写一个应用程序，读取 double 类型的值，并使用上述语句将每个数字四舍五入到最接近的整数。对于处理的每个数字，同时显示原始数字和四舍五入后的数字。

### 6.10 (四舍五入数字)

要将数字四舍五入到特定的小数位，请使用类似 y = Math.floor( x * 10 + 0.5 ) / 10; 的语句；

该语句将 x 四舍五入到十分位（即小数点右侧的第一位），或 y = Math.floor( x * 100 + 0.5 ) / 100；

该语句将 x 四舍五入到百分位（即小数点右侧的第二位）。编写一个应用程序，定义四种方法以不同方式对数字 x 进行四舍五入：

- a) roundToInteger( number )
- b) roundToTenths( number )
- c) roundToHundredths( number )
- d) roundToThousandths( number )

对于读取的每个值，您的程序应显示原始值、四舍五入到最接近整数的数、四舍五入到最接近十分位的数、四舍五入到最接近百分位的数以及四舍五入到最接近千分位的数。

### 6.11 回答以下每个问题：

- a) 选择“随机”数字是什么意思？
- b) 类 Random 的 nextInt 方法为何对模拟机会游戏很有用？
- c) 为何经常需要对 Random 对象生成的值进行缩放或移位？
- d) 为何对现实世界情况进行计算机模拟是一种有用的技术？

### 6.12 编写语句，将随机整数赋值给变量 n，范围如下：

- a) 1 <= n <= 2.
- b) 1 <= n <= 100.
- c) 0 <= n <= 9.
- d) 1000 <= n <= 1112.
- e) -1 <= n <= 1.
- f) -3 <= n <= 11.

### 6.13 编写语句，从以下每个集合中显示一个随机数：

- a) 2, 4, 6, 8, 10.
- b) 3, 5, 7, 9, 11.
- c) 6, 10, 14, 18, 22.

### 6.14 (幂运算)

编写一个方法 integerPower(base, exponent)，返回 base^exponent 的值。

例如，integerPower(3, 4) 计算 3^4（即 3 * 3 * 3 * 3）。假设 exponent 是正非零整数，base 是整数。使用 for 或 while 语句控制计算。不要使用任何 Math 类方法。将此方法纳入应用程序，读取 base 和 exponent 的整数值，并使用 integerPower 方法执行计算。

### 6.15 (斜边计算)

定义一个方法 hypotenuse，在给定直角三角形另外两边长度时计算斜边。该方法应接受两个 double 类型的参数，并以 double 类型返回斜边。将此方法纳入应用程序，读取 side1 和 side2 的值，并使用 hypotenuse 方法执行计算。使用 Math 方法 pow 和 sqrt 确定图 6.15 中每个三角形的斜边长度。[注：类 Math 还提供 hypot 方法来执行此计算。]

| 三角形 | 边 1 | 边 2 |
|---|---|---|
| 1 | 3.0 | 4.0 |
| 2 | 5.0 | 12.0 |
| 3 | 8.0 | 15.0 |

图 6.15 | 练习 6.15 中三角形的边长值。

### 6.16 (倍数)

编写一个方法 isMultiple，用于判断一对整数中，第二个参数是否是第一个参数的倍数。该方法应接受两个整数参数，如果第二个是第一个的倍数则返回 true，否则返回 false。[提示：使用余数运算符。] 将此方法纳入应用程序，输入一系列整数对（每次一对），并确定每对中第二个值是否是第一个值的倍数。

### 6.17 (奇数或偶数)

编写一个方法 isEven，使用余数运算符 (%) 判断整数是否为偶数。该方法应接受一个整数参数，如果整数是偶数则返回 true，否则返回 false。将此方法纳入应用程序，输入一系列整数（每次一个），并确定每个整数是奇数还是偶数。

### 6.18 (显示星号正方形)

编写一个方法 squareOfAsterisks，显示一个由星号组成的实心正方形（行数和列数相同），其边长由整数参数 side 指定。例如，如果 side 为 4，该方法应显示

```
*****
*****
*****
*****
```

将此方法纳入应用程序，从用户读取 side 的整数值，并使用 squareOfAsterisks 方法输出星号。

### 6.19 (显示任意字符的正方形)

修改练习 6.18 中创建的方法，使其接收第二个 char 类型的参数，名为 fillCharacter。使用作为参数提供的 char 来构建正方形。因此，如果 side 为 5 且 fillCharacter 为 #，该方法应显示

```
#####
#####
#####
#####
#####
```

使用以下语句（其中 input 是一个 Scanner 对象）从键盘读取用户输入的字符：

```
char fillCharacter = input.next().charAt( 0 );
```

### 6.20 (圆面积)

编写一个应用程序，提示用户输入圆的半径，并使用名为 circleArea 的方法计算圆的面积。

### 6.21 (分离数字)

编写方法来完成以下每项任务：a) 计算整数 a 除以整数 b 的商的整数部分。b) 计算整数 a 除以整数 b 的整数余数。

