
声明和实例化 n 维数组的一般语法是：

```
dataType[][]...[] arrayName
= new dataType[intExp1][intExp2] ... [intExpn];
```

其中 intExp1、intExp2、... 和 intExpn 是产生正整数值的常量表达式。

访问 n 维数组元素的语法是：

```
arrayName[indexExp1][indexExp2] ... [indexExpn]
```

其中 indexExp1、indexExp2、... 和 indexExpn 是产生非负整数值的表达式。此外，对于每个 i，indexExpi 的值必须非负且小于第 i 维的大小。indexExpi 给出了数组元素在第 i 维中的位置。

例如，语句：

```
double[][][] carDealers = new double[10][5][7];
```

将 carDealers 声明为一个三维数组。第一维的大小是 10，第二维的大小是 5，第三维的大小是 7。第一维的范围是 0 到 9，第二维的范围是 0 到 4，第三维的范围是 0 到 6。数组 carDealers 的基地址是第一个数组元素的地址——即 carDealers[0][0][0] 的地址。数组 carDealers 中元素的总数是 10 * 5 * 7 = 350。

语句：

```
carDealers[5][3][2] = 15564.75;
```

将元素 carDealers[5][3][2] 的值设置为 15564.75。

可以使用循环来处理多维数组。例如，嵌套的 for 循环：

```
for (int i = 0; i < 10; i++)
  for (int j = 0; j < 5; j++)
    for (int k = 0; k < 7; k++)
      carDealers[i][j][k] = 10.00;
```

将数组的每个元素初始化为 10.00。

程序执行期间，如果数组索引越界，程序会抛出 ArrayIndexOutOfBoundsException。异常处理在第 11 章中详细讨论。

## 编程示例：代码检测

当消息以秘密代码通过传输通道传输时，它通常作为一串位（即 0 和 1）传输。由于传输通道中的噪声，传输的消息可能会损坏。也就是说，目的地接收到的消息与传输的消息不相同；某些位可能已更改。有几种技术可以在目的地检查传输消息的有效性。一种技术是传输两次相同的消息。在目的地，对消息的两个副本进行逐位比较。如果相应的位相同，则假设消息已无错误接收。

让我们编写一个程序来检查目的地接收到的消息是否可能无错误。为简单起见，假设代表消息的秘密代码是一串数字（0 到 9）。另外，消息中的第一个数字是消息的长度。例如，如果秘密代码是：

```
7 9 2 7 8 3 5 6
```

那么实际消息长度为 7 位数字，并且传输两次。

上述消息作为以下内容传输：

```
7 9 2 7 8 3 5 6 7 9 2 7 8 3 5 6
```

输入：秘密代码及其副本。

输出：秘密代码、其副本以及一条消息——如果接收到的代码无错误——采用以下形式：

| 代码数字 | 代码数字副本 |
| :--- | :--- |
| 9 | 9 |
| 2 | 2 |
| 7 | 7 |
| 8 | 8 |
| 3 | 3 |
| 5 | 5 |
| 6 | 6 |

消息传输正常。

前面的输出应存储在文件中。

因为我们需要比较秘密代码及其副本的相应数字，所以首先读取秘密代码并将其存储在数组中。然后读取副本的第一个数字并将其与秘密代码的第一个数字比较，依此类推。如果任何相应的数字不相同，则在数字旁边打印一条消息来指示此事实。我们使用数组来存储秘密代码。秘密代码及其副本中的第一个数字指示代码的长度。上述讨论转化为以下算法：

- 1. 提示并读取秘密代码的长度。
- 2. 创建适当长度的数组来存储秘密代码。
- 3. 读取并将秘密代码存储到数组中。
- 4. 读取副本的长度。
- 5. 如果秘密代码及其副本的长度相同，则比较代码。否则，打印错误消息。

为简化 main 方法的定义，让我们编写 readCode 方法来读取秘密代码，并编写 compareCode 方法来比较代码。接下来，我们描述这两个方法。

### readCode

readCode 方法读取并将秘密代码存储在数组中。该方法有一个参数：用于存储秘密代码的数组。readCode 方法的定义如下：

```
public static void readCode(int[] list)
{
    System.out.print("Enter the secret code: ");
    for (int count = 0; count < list.length; count++)
        list[count] = console.nextInt();
    System.out.println();
}
```

### compareCode

该方法将秘密代码与其副本进行比较并打印适当的消息。因此，它必须能够访问包含秘密代码的数组。因此，该方法有一个参数：包含秘密代码的数组。上述讨论转化为 compareCode 方法的以下算法：

- a. 声明变量。
- b. 将布尔变量 codeOk 设置为 true。
- c. 读取秘密代码副本的长度。
- d. 如果秘密代码及其副本的长度不相同，则输出适当的错误消息并终止方法。
- e. 输出标题：代码数字 代码数字副本
- f. 对秘密代码中的每个数字：
    - i. 读取秘密代码副本的下一个数字。
    - ii. 输出来自秘密代码及其副本的相应数字。
    - iii. 如果相应的数字不相同，则输出错误消息并将布尔变量 codeOk 设置为 false。
- g. 如果布尔变量 codeOk 为 true，则输出一条消息指示秘密代码已正确传输；否则，输出错误消息。

按照此算法，compareCode 方法的定义是

```java
public static void compareCode(int[] list)
{
//Step a: Declare the variables
int length2;
int digit;
boolean codeOk;

codeOk = true; //Step b

System.out.println("Enter the length of the copy of "
+ "the secret code \nand a copy of "
+ "the secret code: ");

length2 = console.nextInt(); //Step c

if (list.length != length2) //Step d
{
System.out.println("The original code and "
+ "Its copy are not of "
+ "the same length.");

return;
}

System.out.println("Code Digit Code Digit "
+ "Copy"); //Step e

for (int count = 0; count < list.length; count++) //Step f
{
digit = console.nextInt(); //Step f(i)

System.out.printf("%5d %15d",
list[count], digit); //Step f(ii)

if (digit != list[count]) //Step f(iii)
{
System.out.println(" corresponding code "
+ "digits not the same");
codeOk = false;
}
}
else
    System.out.println();
}
if (codeOk)        //Step g
    System.out.println("Message transmitted OK.");
else
    System.out.println("Error in transmission. "
        + "Retransmit!");
}
```

以下是 main 方法的算法。

- 1. 声明用于存储秘密代码长度的变量。
- 2. 提示用户输入秘密代码的长度。
- 3. 获取秘密代码的长度。
- 4. 创建用于存储秘密代码的数组。
- 5. 调用 readCode 方法读取秘密代码。
- 6. 调用 compareCode 方法比较代码。

## 程序清单

```
//********************************
// Author: D. S. Malik
// Program: Code Detection
// This program checks whether the message received at the
// destination is error-free. If there is an error in the
// message, then the program outputs an error message and
// asks for retransmission.
//********************************
import java.util.*;
public class CodeDetection
{
    static Scanner console = new Scanner(System.in);
    public static void main(String[] args)
    {
        int codeLength;          //Step 1
        System.out.print("Enter the length "
            + "of the code: ");   //Step 2
```
