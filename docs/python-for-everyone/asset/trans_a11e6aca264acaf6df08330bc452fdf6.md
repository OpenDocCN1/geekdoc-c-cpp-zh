

## Science P4.36 船体的一个简单模型由以下公式给出

|y| = \frac{B}{2} \left[ 1 - \left( \frac{2x}{L} \right)^2 \right] \left[ 1 - \left( \frac{z}{T} \right)^2 \right]

其中 B 是舷宽，L 是船长，T 是吃水深度。（注：每个 x 和 z 对应两个 y 值，因为船体从右舷到左舷是对称的。）

![](img/750b92790cdabe8df976962ba8bc905d_237_0.png)

在航海术语中，点 x 处的横截面积称为“剖面”。要计算它，让 z 从 0 变化到 T，分为 n 个增量，每个增量的大小为 T/n。对于每个 z 值，计算 y 的值。然后求和梯形条的面积。右侧显示了 n = 4 时的条带。

编写一个程序，读取 B、L、T、x 和 n 的值，然后输出 x 处的横截面积。

![](img/750b92790cdabe8df976962ba8bc905d_237_1.png)

## Science P4.37 放射性材料的放射性衰变可由方程 A = A_0e^{c(t(\log 2)/h)} 建模，其中 A 是时刻 t 的材料量，A0 是时刻 0 的材料量，h 是半衰期。

锝-99 是一种用于脑部成像的放射性同位素。它的半衰期为 6 小时。你的程序应在患者接受剂量后每小时显示体内相对含量 A / A0，持续 24 小时。

![](img/750b92790cdabe8df976962ba8bc905d_237_2.png)

## Science P4.38 左侧照片显示了一种名为“变压器”的电气设备。变压器通常由绕在铁氧体芯上的线圈构成。下图说明了出现在各种音频设备（如手机和音乐播放器）中的情况。在此电路中，变压器用于将扬声器连接到音频放大器的输出。

![](img/750b92790cdabe8df976962ba8bc905d_237_3.png)

![](img/750b92790cdabe8df976962ba8bc905d_237_4.png)

用于表示变压器的符号旨在暗示两个线圈。变压器的参数 n 称为变压器的“匝数比”。（绕线在芯上形成线圈的次数称为线圈的匝数。匝数比字面上是两个线圈匝数的比值。）

设计电路时，我们主要关注传送到扬声器的功率值——该功率使扬声器产生我们想要听到的声音。假设我们将扬声器直接连接到放大器，而不使用变压器。放大器可用功率的一部分会传送到扬声器。其余可用功率会在放大器本身中损耗。向电路中添加变压器是为了增加传送到扬声器的放大器功率比例。

传送到扬声器的功率 P_s 使用以下公式计算

P_s = R_s \left( \frac{n V_s}{n^2 R_0 + R_s} \right)^2

编写一个程序，模拟所示电路，并将匝数比从 0.01 变化到 2，增量为 0.01，然后确定使传送到扬声器的功率最大化的匝数比值。

- Graphics P4.39 编写一个图形应用程序，显示一个包含 64 个方格的棋盘，白黑相间。

![](img/750b92790cdabe8df976962ba8bc905d_238_0.png)

- Graphics P4.40 使用第 2.6 节的技术，生成正弦波图像。每隔五度绘制一行像素。

![](img/750b92790cdabe8df976962ba8bc905d_238_1.png)

- Graphics P4.41 使用随书提供的图形模块绘制曲线图既简单又有趣。只需绘制 100 条线段，连接点 (x_i, f(x_i)) 和 (x_i + d, f(x_i + d))，其中 x 从 x_min 变化到 x_max，且 d = (x_max - x_min)/100。以这种方式绘制曲线 f(x) = 0.00005x^3 - 0.03x^2 + 4x + 200，其中 x 从 0 变化到 400。

## Graphics P4.42

绘制“四叶玫瑰”图，其极坐标方程为 \( r = \cos(2\theta) \)。让 \(\theta\) 从 0 变化到 \(2\pi\)，共 100 步。每次计算 \(r\)，然后使用公式从极坐标计算 \((x, y)\) 坐标：

```
x = r · cos(θ), y = r · sin(θ)
```

变换 x 和 y 坐标，使曲线适合窗口内。为 a 和 b 选择合适的值：

```
x' = a · x + b
y' = a · y + b
```

## Graphics P4.43

编写一个图形应用程序，绘制如下螺旋线：

![](img/750b92790cdabe8df976962ba8bc905d_239_0.png)

## 自检问题答案

- 1. 23 年。
- 2. 8 年。
- 3. 添加一条语句
  ```
  print(balance)
  ```
  作为 while 循环中的最后一条语句。
- 4. 程序输出相同。这是因为 14 年后的余额略低于 20,000 美元，而加上第 15 年后略高于 20,000 美元。
- 5. 2 4 8 16 32 64 128
  注意，即使 128 大于 100，它仍会被打印。
- 6. n 输出

| n | 输出 |
|---|--------|
| 5 | 4 |
| 4 | 3 |
| 3 | 2 |
| 2 | 2 |
| 1 | 1 |
| 0 | 0 |
| -1 | -1 |

- 7. n 输出

| n | 输出 |
|---|--------|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 3 |

- 8. a n r i
  ```
  2 4 1 1
    2 2 2
        3 3
            4 4
                5 5
                16 5
  ```
  该代码计算 a 的 n 次幂。
- 9. n 输出

| n | 输出 |
|---|--------|
| 1 | 1 |
| 11 | 11 |
| 21 | 21 |
| 31 | 31 |
| 41 | 41 |
| 51 | 51 |
| 61 | 61 |
| ... | ... |

  这是一个无限循环。n 永远不等于 50。
- 10. count temp

| count | temp |
|-------|------|
| 1 | 129 |
| 2 | 12.9 |
| 9 | 1.23 |

  这得出了正确答案。数字 123 有 3 位数字。

  count temp

| count | temp |
|-------|------|
| 1 | 100 |
| 2 | 10.0 |

  这得出了错误答案。数字 100 也有 3 位数字。循环条件应为
  ```
  while temp > 10 :
  ```

- 11. 未输入任何数据。
- 12. 第一次检查在读取哨兵值后结束循环。第二次检查确保哨兵值不作为输入值处理。
- 13. while 循环永远不会被进入。用户永远不会被提示输入。因为 count 保持为 0，程序随后会打印 "未输入任何数据"。
- 14. float 函数会导致异常。
- 15. 计算平均值

  ```
  Enter scores, Q to quit: 90 80 90 100 80 Q
  The average is 88
  (Program exits)
  ```

- 16. 简单转换

  ```
  Your conversion question: How many inches are 50 cm
  50 cm = 11.81 in
  [Program exits] Run program again for another question

  Unknown unit

  Your conversion question: How many inches are 50 cm?
  Unknown unit: inches
  Known units are in, ft, mi, mm, cm, m, km, oz, lb, kg, top, furlong, gal
  (Program exits)

  Program doesn't understand question syntax

  Your conversion question: What is an aardvark?
  Please formulate your question as 'How many [unit] are [value] [unit]?'
  (Program exits)
  ```

- 17. 一个分数不够

  ```
  Enter scores, Q to quit: 90 Q
  Error: At least two scores are required.
  (Program exits)
  ```

- 18. 使用到目前为止所涵盖的 Python 特性，无法实现此接口。程序无法知道用户在单行上输入了多个值。
- 19. 比较两个利率

  ```
  First interest rate in percent: 5
  Second interest rate in percent: 10
  Year: 5% 10%
  ```

| 年份 | 5% | 10% |
|------|-----|-----|
| 0 | 10000.00 | 10000.00 |
| 1 | 10500.00 | 11000.00 |
| 2 | 11025.00 | 12100.00 |
| 3 | 11576.25 | 13310.00 |
| 4 | 12155.06 | 14641.00 |
| 5 | 12762.82 | 16105.10 |

  此行说明 1 表示第一年结束

- 20. 总和为零。
- 21. total = 0.0
  inputStr = input("Enter value: ")
  while inputStr != "" :
      value = float(inputStr)
      if value > 0 :
          total = total + value
      inputStr = input("Enter value: ")

- 22. 我们使用空字符串作为哨兵值。在尝试将输入转换为整数之前，必须先检查它。
- 23. 除非输入包含零或负数，否则最小值会被错误地计算为 0。
- 24. 对 int 函数的初始调用会导致异常。一种解决方案是在继续之前检查第一个输入是否不为空。
- 25. year = 1
  while year <= numYears :
      interest = balance * RATE / 100
      balance = balance + interest
      print("%4d %10.2f %f" % (year, balance))
      year = year + 1

- 26. 11 个数字：109 87 6 5 4 3 2 10
- 27. for i in range(10, 21, 2) :
      print(i)

- 28. sum = 0
  for i in range(1, n + 1) :
      sum = sum + 1

- 29. 在这种情况下不能使用 for 循环，因为你不知道循环需要执行多少次才能使余额翻倍。
- 30. 内层循环中的所有值都应显示在同一行上。
- 31. 将第 10、14 和 23 行更改为 for n in range(NMAX + 1)。将 NMAX 更改为 5。

