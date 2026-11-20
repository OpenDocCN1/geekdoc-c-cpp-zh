

Math.sin(0.0) = 0.000000
Math.sqrt(900.0) = 30.000000
Math.tan(0.0) = 0.000000

## 6.4 答案：

- a) double hypotenuse(double side1, double side2)
- b) int smallest(int x, int y, int z)
- c) void instructions()
- d) float intToFloat(int number)

## 6.5 答案：

- a) 错误：方法 h 在方法 g 内部声明。
  更正：将 h 的声明移到 g 的声明之外。
- b) 错误：该方法应返回一个整数，但没有返回。
  更正：删除变量 result，并将语句 `return x + y;` 放入方法中；或在方法体末尾添加以下语句：`return result;`
- c) 错误：参数列表右括号后的分号不正确，且分号不应在方法中重新声明。
  更正：删除参数列表右括号后的分号，并删除声明 `float a;`
- d) 错误：方法在不应返回值时返回了一个值。
  更正：将返回类型从 `void` 改为 `int`。

## 6.6 以下解决方案计算球体的体积，使用用户输入的半径：

```java
1 // Exercise 6.6: Sphere.java
2 // Calculate the volume of a sphere.
3 import java.util.Scanner;
4
5 public class Sphere
6 {
7 // obtain radius from user and display volume of sphere
8 public static void main(String[] args) {
9 Scanner input = new Scanner(System.in);
10
11 System.out.print("Enter radius of sphere: ");
12 double radius = input.nextDouble();
13
14 System.out.printf("Volume is %f\n", sphereVolume(radius));
15 }
16
17 // calculate and return sphere volume
18 public static double sphereVolume(double radius) {
19 double volume = (4.0 / 3.0) * Math.PI * Math.pow(radius, 3);
20 return volume;
21 }
}
```

```
Enter radius of sphere: 4
Volume is 268.082573
```

## 练习

## 6.7 执行以下每条语句后，x 的值是多少？

- a) x = Math.abs(-7.5);
- b) x = Math.floor(5 + 2.5);
- c) x = Math.abs(9) + Math.ceil(2.2);
- d) x = Math.ceil(1.5 + 2);
- e) x = Math.abs(-5) + Math.abs(4);
- f) x = Math.ceil(6.4 - Math.floor(3.2));
- g) x = Math.ceil(-Math.abs(-8 + Math.floor(-2.5)));

## 6.8 (停车费)

一个停车场最多停放三小时的最低费用为 2.00 美元。停车场对超过三小时的每个小时或不足一个小时的部分额外收取 0.50 美元。任何给定 24 小时期间的最高收费为 10.00 美元。假设没有车辆一次停放超过 24 小时。编写一个应用程序，计算并显示昨天在停车场停车的每位客户的停车费用。你应该输入每位客户停放的小时数。程序应显示当前客户的费用，并计算并显示昨天收据的运行总额。它应使用 calculateCharges 方法来确定每位客户的费用。

## 6.9 (四舍五入)

double y = Math.floor(x + 0.5); 将数字 x 四舍五入到最接近的整数，并将结果赋给 y。编写一个应用程序，读取 double 值并使用上述语句将每个数字四舍五入到最接近的整数。对于处理的每个数字，同时显示原始数字和四舍五入后的数字。

## 6.10 (四舍五入)

要将数字四舍五入到特定的小数位数，请使用类似 double y = Math.floor(x * 10 + 0.5) / 10; 的语句，它将 x 四舍五入到十分位（即小数点右侧的第一位），或 double y = Math.floor(x * 100 + 0.5) / 100;，它将 x 四舍五入到百分位（即小数点右侧的第二位）。

- a) roundToInteger(number)
- b) roundToTenths(number)
- c) roundToHundredths(number)
- d) roundToThousandths(number)

对于读取的每个值，你的程序应显示原始值、四舍五入到最接近整数的数字、四舍五入到最接近十分位的数字、四舍五入到最接近百分位的数字，以及四舍五入到最接近千分位的数字。

## 6.11 回答以下每个问题：

- a) 选择数字“随机”是什么意思？
- b) 为什么类 SecureRandom 的 nextInt 方法对于模拟机会游戏很有用？
- c) 为什么通常需要缩放或移位 SecureRandom 对象生成的值？
- d) 为什么对现实世界情况进行计算机模拟是一种有用的技术？

## 6.12 编写语句，将随机整数赋给变量 n，范围如下：

- a) 2 <= n <= 6。
- b) 4 <= n <= 50。
- c) 0 <= n <= 7。
- d) 1000 <= n <= 1030。
- e) -5 <= n <= 1。
- f) -2 <= n <= 9。

## 6.13 编写语句，将显示以下每个集合中的一个随机数：

- a) 0, 3, 6, 9, 12。
- b) 1, 2, 4, 8, 16, 32。
- c) 10, 20, 30, 40。

## 6.14 (Floor 和 Ceil)

编写两个方法 myFloor 和 myCeil，myFloor(double num) 接受一个正 double 变量 num，int myCeil(double num)。myFloor 方法接受 num 并返回小于或等于 x 的最大整数。myCeil 函数接受 num 并找到大于或等于 x 的最小数字。不要使用任何 Math 类方法。将此方法纳入应用程序，向函数发送一个 double 值并测试它们计算所需输出的能力。

## 6.15 (斜边计算)

(斜边计算) 定义一个方法 hypotenuse，当给定直角三角形另外两边的长度时，计算斜边。该方法应接受两个 double 类型的参数，并以 double 返回斜边。将此方法纳入应用程序，读取 side1 和 side2 的值，并使用 hypotenuse 方法进行计算。使用 Math 方法 pow 和 sqrt 确定图 6.14 中每个三角形的斜边长度。[注：类 Math 还提供 hypot 方法来执行此计算。]

| 三角形 | 边 1 | 边 2 |
|---|---|---|
| 1 | 3.0 | 4.0 |
| 2 | 5.0 | 12.0 |
| 3 | 8.0 | 15.0 |

图 6.14 练习 6.15 中三角形的边长值。

## 6.16 (倍数)

(倍数) 编写一个方法 isMultiple，用于确定一对整数中，第二个整数是否是第一个整数的倍数。该方法应接受两个整数参数，如果第二个是第一个的倍数则返回 true，否则返回 false。[提示：使用余数运算符。] 将此方法纳入应用程序，输入一系列整数对（一次一对），并确定每对中的第二个值是否是第一个值的倍数。

## 6.17 (能被 5 整除)

(能被 5 整除) 编写方法 isDivisible，使用余数运算符 (%) 确定十个输入整数是否能被 5 整除。该方法应接受一个整数参数，如果该整数能被 5 整除则返回 true，否则返回 false。将此方法纳入应用程序，输入一系列整数（一次一个）并确定结果。

## 6.18 (显示星号方块)

(显示星号方块) 编写一个方法 squareOfAsterisks，显示一个实心方块（行数和列数相同），其边长由整数参数 side 指定。例如，如果 side 为 4，该方法应显示

```
****
****
****
****
```

将此方法纳入应用程序，从用户处读取 side 的整数值，并使用 squareOfAsterisks 方法输出星号。

## 6.19 (显示任意字符方块)

(显示任意字符方块) 修改练习 6.18 中创建的方法，以接收第二个 char 类型的参数 fillCharacter。使用作为参数提供的 char 形成方块。因此，如果 side 为 5 且 fillCharacter 为 #，该方法应显示

```
#####
#####
#####
#####
#####
```

使用以下语句（其中 input 是 Scanner 对象）从键盘读取一个字符：
// next() returns a String and charAt(0) gets the String's first character
char first = input.next().charAt(0);

## 6.20 (测试闰年)

编写一个应用程序，提示用户输入任意年份，并使用名为 `isLeapYear` 的方法检查它是否为闰年。

## 6.21 (美化字符串)

编写方法，完成以下每个任务：

- a) 检查字符串是否以句号结尾，如果不是，则添加句号。
- b) 检查字符串是否以大写字母开头，如果不是，则将首字母大写。
- c) 使用部分 (a) 和 (b) 中开发的方法编写一个方法 beautifyString，它从用户处接收一个字符串，然后调用 (a) 和 (b) 中的方法，确保字符串格式正确，换句话说，字符串末尾有句号，且首字母大写。确保输出美化后的字符串！

## 6.22 (温度转换)

实现以下整数方法：

- a) 方法 Kelvin 返回摄氏温度的开尔文等效值，使用计算 Kelvin = Celsius + 273.15；
- b) 方法 Celsius 返回开尔文温度的摄氏等效值，使用计算 Celsius = Kelvin - 273.15；
- c) 使用部分 (a) 和 (b) 中的方法编写一个应用程序，使用户能够输入开尔文温度并显示摄氏等效值，或输入摄氏温度并显示开尔文等效值。

## 6.23 (回文数字)

如果正整数的数字顺序反转后值相同，则称为回文数。例如，12321 是回文数，但 12563 不是。编写一个方法来确定一个数字是否是回文数。在应用程序中使用此方法，确定用户输入的数字是否是回文数，并将结果打印到控制台。

## 6.24 (完美数)

如果整数的因数（包括 1，但不包括数字本身）之和等于该数字，则称为完美数。例如，6 是完美数，因为 6 = 1 + 2 + 3。编写一个方法 isPerfect，用于确定参数 number 是否是完美数。在应用程序中使用此方法，显示 1 到 1000 之间的所有完美数。显示每个完美数的因数，以确认该数字确实是完美数。通过测试远大于 1000 的数字来挑战你的计算机的计算能力。显示结果。

## 6.25 (质数)

如果正整数只能被 1 和它本身整除，则称为质数。例如，2、3、5 和 7 是质数，但 4、6、8 和 9 不是。数字 1 根据定义不是质数。

- a) 编写一个方法来确定一个数字是否是质数。

