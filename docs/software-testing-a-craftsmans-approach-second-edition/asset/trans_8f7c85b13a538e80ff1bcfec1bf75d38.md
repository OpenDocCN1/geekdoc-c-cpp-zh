

![](img/7c7320dd48da670d4f4cad64e5051f36_43_0.png)

![](img/7c7320dd48da670d4f4cad64e5051f36_43_1.png)

图 2.2 结构化三角形程序实现的数据流图。

请注意，有六条路径可到达 NotATriangle 框（12.1–12.6），三条路径可到达 Isosceles 框（15.1–15.3）。

## 2.2.4 结构化实现

图 2.2 是三角形程序的数据流图描述。我们可以将其实现为带有三个指示过程的主程序。我们将在以后的单元测试中使用此示例，因此，这三个过程已合并为一个伪代码程序。注释行将代码部分与图 2.2 给出的分解相关联。

```
Program triangle2 'Structured programming version of simpler specification
Dim a,b,c As Integer
Dim IsATriangle As Boolean
'
'Step 1: Get Input
Output("Enter 3 integers which are sides of a triangle")
Input(a,b,c)
Output("Side A is ", a)
Output("Side B is ", b)
Output("Side C is ", c)
'
'Step 2: Is A Triangle?
If (a < b + c) AND (b < a + c) AND (c < a + b)
Then IsATriangle = True
Else IsATriangle = False
End If
'
```

### 步骤 3：确定三角形类型

```
If IsATriangle
    Then If (a = b) AND (b = c)
        Then Output("Equilateral")
        Else If (a <> b) AND (a <> c) AND (b <> c)
            Then Output("Scalene")
            Else Output("Isosceles")
        EndIf
    EndIf
Else Output("Not a Triangle")
EndIf
End triangle2
```

### Program triangle3 '改进规范的结构化编程版本

```
Dim a,b,c As Integer
Dim c1, c2, c3, IsATriangle As Boolean

' Step 1: Get Input
Do
    Output("Enter 3 integers which are sides of a triangle")
    Input(a,b,c)
    c1 = (1 <= a) AND (a <= 200)
    c2 = (1 <= b) AND (b <= 200)
    c3 = (1 <= c) AND (c <= 200)
    If NOT(c1)
        Then Output("Value of a is not in the range of permitted values")
    EndIf
    If NOT(c2)
        Then Output("Value of b is not in the range of permitted values")
    EndIf
    If NOT(c3)
        Then Output("Value of c is not in the range of permitted values")
    EndIf
Until c1 AND c2 AND c3
Output("Side A is ",a)
Output("Side B is ",b)
Output("Side C is ",c)

' Step 2: Is A Triangle?
If (a < (b + c)) AND (b < (a + c)) AND (c < (a + b))
    Then IsATriangle = True
    Else IsATriangle = False
EndIf

' Step 3: Determine Triangle Type
If IsATriangle
    Then If (a = b) AND (b = c)
        Then Output("Equilateral")
        Else If (a <> b) AND (a <> c) AND (b <> c)
            Then Output("Scalene")
            Else Output("Isosceles")
        EndIf
    EndIf
Else Output("Not a Triangle")
EndIf
End triangle3
```

## 2.3 NextDate 函数

三角形程序的复杂性源于输入与正确输出之间的关系。我们将使用 NextDate 函数来说明另一种复杂性——输入变量之间的逻辑关系。

### 2.3.1 问题描述

NextDate 是三个变量（月、日、年）的函数。它返回输入日期之后一天的日期。月、日、年变量具有整数值，并受以下条件约束：

- c1. 1 ≤ month ≤ 12
- c2. 1 ≤ day ≤ 31
- c3. 1812 ≤ year ≤ 2012

与三角形程序一样，我们可以使规范更具体。这需要为日、月、年输入值的无效值定义响应。我们还可以为无效的逻辑组合定义响应，例如任何年份的6月31日。如果条件 c1、c2 或 c3 中的任何一个失败，NextDate 将生成一个输出，指示相应变量的值超出范围——例如，“月份值不在范围 1..12 内”。由于存在大量无效的日–月–年组合，NextDate 将这些合并为一条消息：“无效输入日期。”

### 2.3.2 讨论

NextDate 函数中存在两种复杂性来源：之前讨论过的输入域的复杂性，以及确定闰年的规则。一年长365.2422天，因此闰年用于解决“多出一天”的问题。如果我们每四年宣布一个闰年，就会产生轻微误差。格里高利历（以教皇格里高利命名）通过调整世纪年的闰年来解决这个问题。因此，如果一年能被4整除，则它是闰年，除非它是世纪年。只有当世纪年是400的倍数时，它才是闰年（Inglis, 1961）；因此，1992年、1996年和2000年是闰年，而1900年不是闰年。NextDate 函数还说明了软件测试的一个侧面。许多时候，我们会发现齐夫定律（Zipf's Law）的例子，该定律指出80%的活动发生在20%的空间中。请注意源代码中有多少部分用于闰年考虑。在第二个实现中，请注意有多少代码用于输入值验证。

### 2.3.3 实现

```
Program NextDate1 'Simple version
Dim tomorrowDay,tomorrowMonth,tomorrowYear As Integer
Dim day,month,year As Integer
Output("Enter today's date in the form MM DD YYYY")
Input(month,day,year)
Case month Of
Case 1: month Is 1,3,5,7,8, Or 10: '31 day months (except Dec.)
If day < 31
Then tomorrowDay = day + 1
Else
tomorrowDay = 1
tomorrowMonth = month + 1
EndIf
Case 2: month Is 4,6,9, Or 11 '30 day months
If day < 30
Then tomorrowDay = day + 1
Else
tomorrowDay = 1
tomorrowMonth = month + 1
EndIf
Case 3: month Is 12: 'December
If day < 31
Then tomorrowDay = day + 1
Else
tomorrowDay = 1
tomorrowMonth = 1
If year = 2012
Then Output("2012 is over")
Else tomorrowYear = year + 1
EndIf
EndIf
Case 4: Month Is 2: 'February
If day < 28
Then tomorrowDay = day + 1
Else
If day = 28
Then
If year is a leap year
Then tomorrowDay = 29 'leap year
Else 'not a leap year
tomorrowDay = 1
tomorrowMonth = 3
EndIf
ElseIf day = 29
Then tomorrowDay = 1
tomorrowMonth = 3
Else Output("Cannot have Feb.", day)
EndIf
EndIf
EndIf
EndCase
Output("Tomorrow's date is", tomorrowMonth, tomorrowDay, tomorrowYear)
'even invalid dates are printed
End NextDate
```

```
Program NextDate2 Improved version
Dim tomorrowDay,tomorrowMonth,tomorrowYear As Integer
Dim day,month,year As Integer
Dim c1, c2, c3 As Boolean
Do
Output("Enter today's date in the form MM DD YYYY")
Input(month,day,year)
c1 = (1 <= day) AND (day <= 31)
c2 = (1 <= month) AND (month <= 12)
c3 = (1812 <= year) AND (year <= 2012)
If NOT(c1)
Then Output("Value of day not in the range 1..31")
EndIf
If NOT(c2)
Then Output("Value of month not in the range 1..12")
EndIf
If NOT(c3)
Then Output("Value of year not in the range 1812..2012")
EndIf
Until c1 AND c2 AND c3

Case month Of
Case 1: month Is 1,3,5,7,8, Or 10: '31 day months (except Dec.)
If day < 31
Then tomorrowDay = day + 1
Else
tomorrowDay = 1
tomorrowMonth = month + 1
EndIf
Case 2: month Is 4,6,9, Or 11 '30 day months
If day < 30
Then tomorrowDay = day + 1
Else
If day = 30
Then tomorrowDay = 1
tomorrowMonth = month + 1
Else Output("Invalid Input Date")
EndIf
EndIf
EndIf
Case 3: month Is 12: 'December
If day < 31
Then tomorrowDay = day + 1
Else
tomorrowDay = 1
tomorrowMonth = 1
If year = 2012
Then Output("Invalid Input Date")
Else tomorrowYear = year + 1
EndIf
Case 4: Month Is 2: 'February
If day < 28
Then tomorrowDay = day + 1
Else
If day = 28
Then
If year is a leap year
Then tomorrowDay = 29 'leap day
Else
tomorrowDay = 1
tomorrowMonth = 3
EndIf
Else
If day = 29
Then
If year is a leap year
Then tomorrowDay = 1
tomorrowMonth = 3
Else
If day > 29
Then Output("Invalid Input Date")
EndIf
EndIf
EndIf
EndIf
EndIf
EndCase
Output("Tomorrow's date is", tomorrowMonth, tomorrowDay, tomorrowYear)
End NextDate2
```

## 2.4 佣金问题

我们的第三个示例更典型地反映了商业计算。它包含计算与决策的混合，因此会引发有趣的测试问题。

### 2.4.1 问题描述

前亚利桑那领地的一名步枪销售员销售由密苏里州枪匠制造的步枪枪机、枪托和枪管。枪机售价45美元，枪托售价30美元，枪管售价25美元。销售员每月必须至少销售一支完整步枪，且产量限制使得销售员一个月最多可销售70个枪机、80个枪托和90个枪管。每次拜访城镇后，销售员会向密苏里州枪匠发送一封电报，报告该城镇销售的枪机、枪托和枪管数量。月底时，销售员会发送一封非常简短的电报，显示售出-1个枪机。枪匠随后知道当月销售已完成，并按以下方式计算销售员的佣金：销售额在1000美元及以下部分按10%计提佣金，接下来的800美元按15%计提佣金，超过1800美元的部分按20%计提佣金。佣金程序生成一份月度销售报告，列出售出的枪机、枪托和枪管总数、销售员的总美元销售额，最后是佣金。

### 2.4.2 讨论

此示例有些刻意，以便让读者快速看到算术过程。考虑其他几个变量的加性函数（例如填写美国1040所得税表时的各种计算）可能更现实。（我们将继续使用步枪。）此问题可分为三个不同的部分：输入数据部分（我们可以在其中处理输入数据验证，如我们在三角形和 NextDate 程序中所做的）、销售计算部分和佣金计算部分。这次，我们将省略输入数据验证部分。我们将使用典型的MIS数据收集应用程序中常见的哨兵控制 While 循环来复制电报约定。

