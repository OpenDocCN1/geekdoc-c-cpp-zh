

这里是示例运行：

```
Enter a degree in Celsius: 43 [Enter]
43 Celsius is 109.4 Fahrenheit
```

## 2.2 (计算圆柱体积) 编写一个程序，读取圆柱的半径和长度，并使用以下公式计算面积和体积：

area = radius * radius * pi
volume = area * length

这里是示例运行：

```
Enter the radius and length of a cylinder: 5.5 12 [Enter]
The area is 95.0331
The volume is 1140.4
```

## 2.3 (将英尺转换为米) 编写一个程序，读取英尺数，将其转换为米，并显示结果。一英尺是 0.305 米。这里是示例运行：

```
Enter a value for feet: 16.5 [Enter]
16.5 feet is 5.0325 meters
```

## 2.4 (将磅转换为千克) 编写一个程序，将磅转换为千克。程序提示用户输入磅数，将其转换为千克，并显示结果。一磅是 0.454 千克。这里是示例运行：

```
Enter a number in pounds: 55.5 [Enter]
55.5 pounds is 25.197 kilograms
```

## 2.5 (财务应用：计算小费) 编写一个程序，读取小计和小费率，然后计算小费和总额。例如，如果用户输入小计为 10，小费率为 15%，程序显示小费为 $1.5，总额为 $11.5。这里是示例运行：

```
Enter the subtotal and a gratuity rate: 10 15 [Enter]
The gratuity is $1.5 and total is $11.5
```

## 2.6 (求整数各位数字之和) 编写一个程序，读取 0 到 1000 之间的整数，并将整数中的所有数字相加。例如，如果整数是 932，则其所有数字之和为 14。

提示：使用 % 运算符提取数字，使用 / 运算符移除已提取的数字。例如，932 % 10 = 2 且 932 / 10 = 93。

这里是示例运行：

```
Enter a number between 0 and 1000: 999 [Enter]
The sum of the digits is 27
```

## 2.7 (查找年数) 编写一个程序，提示用户输入分钟数（例如，10 亿分钟），并显示分钟数对应的年数和天数。为简化起见，假设一年有 365 天。这里是示例运行：

```
Enter the number of minutes: 1000000000 [Enter]
1000000000 minutes is approximately 1902 years and 214 days
```

## 2.8 (当前时间) 清单 2.9，ShowCurrentTime.cpp，给出了一个显示格林威治标准时间 (GMT) 的程序。修改该程序，使其提示用户输入相对于 GMT 的时区偏移量，并显示指定时区的时间。这里是示例运行：

```
Enter the time zone offset to GMT: -5 [Enter]
The current time is 4:50:34
```

## 2.9 (物理：加速度) 平均加速度定义为速度变化量除以发生变化所需的时间，如下公式所示：

$a = \frac{v_1 - v_0}{t}$

编写一个程序，提示用户输入起始速度 v0（米/秒）、结束速度 v1（米/秒）和时间跨度 t（秒），并显示平均加速度。这里是示例运行：

```
Enter v0, v1, and t: 5.5 50.9 4.5 [Enter]
The average acceleration is 10.0889
```

## 2.10 (科学：计算能量) 编写一个程序，计算将水从初始温度加热到最终温度所需的能量。程序应提示用户输入水的重量（千克）、水的初始温度和最终温度。计算能量的公式为

Q = M * (finalTemperature - initialTemperature) * 4184

其中 M 是水的重量（千克），温度单位为摄氏度，能量 Q 以焦耳为单位。这里是示例运行：

```
Enter the amount of water in kilograms: 55.5 [Enter]
Enter the initial temperature: 3.5 [Enter]
Enter the final temperature: 10.5 [Enter]
The energy needed is 1625484.0
```

## 2.11 (人口预测) 重写编程练习 1.11，提示用户输入年数，并显示该年数后的人口。使用编程练习 1.11 中的提示来编写此程序。程序的示例运行如下：

```
Enter the number of years: 5 [Enter]
The population in 5 years is 325932970
```

## 2.12 (物理：求跑道长度) 已知飞机的加速度 a 和起飞速度 v，可使用以下公式计算飞机起飞所需的最小跑道长度：

length = v² / 2a

编写一个程序，提示用户输入 v（米/秒，m/s）和加速度 a（米/秒平方，m/s²），并显示最小跑道长度。这里是示例运行：

```
Enter speed and acceleration: 60 3.5
The minimum runway length for this airplane is 514.286
```

## 2.13 (财务应用：复利值) 假设你每月将 100 美元存入年利率为 5% 的储蓄账户。因此，月利率为 0.05/12 = 0.00417。第一个月后，账户中的值变为

100 * (1 + 0.00417) = 100.417

第二个月后，账户中的值变为

(100 + 100.417) * (1 + 0.00417) = 201.252

第三个月后，账户中的值变为

(100 + 201.252) * (1 + 0.00417) = 302.507

依此类推。

编写一个程序，提示用户输入每月存款金额，并显示第六个月后的账户值。（在编程练习 5.32 中，你将使用循环来简化代码，并显示任意月份的账户值。）

```
Enter the monthly saving amount: 100
After the sixth month, the account value is $608.81
```

## 2.14 (健康应用：BMI) 身体质量指数 (BMI) 是衡量体重健康状况的指标。它可以通过将体重（千克）除以身高（米）的平方来计算。编写一个程序，提示用户输入体重（磅）和身高（英寸），并显示 BMI。注意，一磅是 0.45359237 千克，一英寸是 0.0254 米。这里是示例运行：

![](img/ee1edca5e149dc7b6a059a942086b278_91_0.png)

```
Enter weight in pounds: 95.5
Enter height in inches: 50
BMI is 26.8573
```

## 2.15 (几何：两点间的距离) 编写一个程序，提示用户输入两个点 (x1, y1) 和 (x2, y2)，并显示它们之间的距离。

计算距离的公式为 \(\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}\)。注意，可以使用 pow(a, 0.5) 来计算 \(\sqrt{a}\)。这里是示例运行：

```
Enter x1 and y1: 1.5 -3.4
Enter x2 and y2: 4 5
The distance between the two points is 8.764313445842194
```

## 2.16 (几何：六边形面积) 编写一个程序，提示用户输入六边形的边长，并显示其面积。计算六边形面积的公式为

Area = \(\frac{3\sqrt{3}}{2}s^2\),

其中 s 是边长。这里是示例运行：

```
Enter the side: 5.5
The area of the hexagon is 78.5895
```

## 2.17 (科学：风寒温度) 外面冷吗？光靠温度还不足以得出答案。风速、相对湿度和日照等其他因素在确定外面寒冷程度方面起着重要作用。2001 年，国家气象局 (NWS) 实施了新的风寒温度，使用温度和风速来测量寒冷程度。公式为：

\(t_{wc} = 35.74 + 0.6215t_a - 35.75v^{0.16} + 0.4275t_a v^{0.16}\)

其中 \(t_a\) 是以华氏度为单位的外部温度，\(v\) 是以英里/小时为单位的风速。\(t_{wc}\) 是风寒温度。该公式不适用于风速低于 2 英里/小时或温度低于 -58°F 或高于 41°F 的情况。

编写一个程序，提示用户输入 -58°F 到 41°F 之间的温度以及大于或等于 2 的风速，并显示风寒温度。使用 pow(a, b) 来计算 \(v^{0.16}\)。这里是示例运行：

```
Enter the temperature in Fahrenheit: 5.3
Enter the wind speed in miles per hour: 6
The wind chill index is -5.56707
```

## 2.18 (打印表格) 编写一个程序，显示以下表格：

| x | y | pow(x, y) |
|---|---|---|
| 2.5 | 1.2 | 3.00281 |
| 5.0 | 2.4 | 47.5913 |
| 1.2 | 3.6 | 1.92776 |
| 2.4 | 5.0 | 79.6262 |
| 3.6 | 2.5 | 24.5899 |

## 2.19 (几何：三角形面积) 编写一个程序，提示用户输入三角形的三个点 (x1, y1)、(x2, y2)、(x3, y3)，并显示其面积。计算三角形面积的公式为

\(s = (side1 + side2 + side3)/2;\)
\(area = \sqrt{s(s - side1)(s - side2)(s - side3)}\)

