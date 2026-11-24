

里氏震级是衡量地震强度的一种度量。震级每跨越一个阶梯，例如从 6.0 到 7.0，就表示地震强度增加十倍。

在此例中，共有五个分支：四个分支分别对应四种损坏描述，另一个分支对应无破坏的情况。图 4 展示了这个多分支语句的流程图。

你可以使用多个 if 语句来实现多个分支，如下所示：

```
if richter > 8.0 :
    print("Most structures fall")
else :
    if richter > 7.0 :
        print("Many buildings destroyed")
    else :
        if richter > 6.0 :
            print("Many buildings considerably damaged, some collapse")
        else :
            if richter > 4.5 :
                print("Damage to poorly constructed buildings")
            else :
                print("No destruction of buildings")
```

但这会变得难以阅读，并且随着分支数量的增加，由于所需的缩进，代码会越来越向右偏移。Python 提供了特殊的 elif 构造，用于创建包含多分支的 if 语句。使用 elif 语句，上述代码段可以重写为

```
if richter > 8.0 :
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
else :
    print("No destruction of buildings")
```

一旦四个测试中有一个成功，就会显示效果，且不再尝试进一步的测试。如果四种情况都不适用，则适用最终的 else 子句，并打印一条默认消息。

在这里，你必须对条件进行排序，并首先针对最大的临界值进行测试。

假设我们颠倒测试的顺序：

```
if richter > 4.5 : # Tests in wrong order
    print("Damage to poorly constructed buildings")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 8.0 :
    print("Most structures fall")
```

这行不通。假设 richter 的值为 7.1。该值至少为 4.5，匹配第一个情况。其他测试将永远不会被尝试。

补救方法是先测试更具体的条件。在这里，条件 richter > 8.0 比条件 richter > 7.0 更具体，而条件 richter > 4.5 比前两个条件都更通用（即，被更多值满足）。

使用多个 if 语句时，应在更具体的条件之后测试通用条件。

## 图 4
多个分支

![](img/750b92790cdabe8df976962ba8bc905d_134_0.png)

在此示例中，使用 if/elif 序列也很重要，而不仅仅是多个独立的 if 语句。请考虑这一系列独立测试。

```
if (richter > 8.0) : # Didn't use else
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
```

现在这些分支不再互斥。如果 richter 为 7.1，则最后三个测试都匹配，将打印三条消息。

给定里氏震级时，打印地震描述的完整程序如下所示。

```
ch03/earthquake.py

##
# This program prints a description of an earthquake, given the Richter scale magnitude.
#
#
# Obtain the user input.
richter = float(input("Enter a magnitude on the Richter scale: "))
#
# Print the description.
if richter > 8.0 :
    print("Most structures fall")
elif richter > 7.0 :
    print("Many buildings destroyed")
elif richter > 6.0 :
    print("Many buildings considerably damaged, some collapse")
elif richter > 4.5 :
    print("Damage to poorly constructed buildings")
else :
    print("No destruction of buildings")
```

![](img/750b92790cdabe8df976962ba8bc905d_135_0.png)

- 16. 在一个游戏程序中，玩家 A 和 B 的得分存储在变量 scoreA 和 scoreB 中。假设得分较大的玩家获胜，编写一个 if/elif 序列，打印出 "A won"、"B won" 或 "game tied"。

- 17. 编写一个包含三个分支的条件语句：如果 x 为正，则将 s 设为 1；如果 x 为负，则将 s 设为 -1；如果 x 为零，则将 s 设为 0。

- 18. 如何仅使用两个分支来完成自测 17 的任务？

- 19. 初学者有时会编写如下语句：
  ```
  if price > 100 :
      discountedPrice = price - 20
  elif price < 100 :
      discountedPrice = price - 10
  ```
  解释如何改进这段代码。

- 20. 假设用户在地震程序中输入 -1，将打印什么？

- 21. 假设我们希望地震程序检查用户是否输入了负数。你会在 if 语句中添加什么分支，以及在哪里添加？

**练习** 现在你可以尝试本章末尾的这些练习：R3.22、P3.9、P3.34。

## 3.5 问题求解：流程图

流程图由任务、输入/输出和决策元素组成。

你在本章前面已经见过流程图的示例。流程图展示了解决问题所需的决策和任务结构。当你需要解决复杂问题时，绘制流程图以可视化控制流是个好主意。基本流程图元素如图 5 所示。

## 图 5 流程图元素

![](img/750b92790cdabe8df976962ba8bc905d_136_0.png)

> 决策的每个分支都可以包含任务和进一步的决策。

基本思想很简单。按应执行的顺序链接任务和输入/输出框。每当需要做出决策时，绘制一个带有两个结果的菱形（参见图 6）。
每个分支可以包含一系列任务，甚至还可以包含其他决策。如果一个值有多种选择，请按图 7 所示进行布局。
编写流程图时，你需要注意一个问题。不受约束的分支和合并可能导致“意大利面条代码”，即程序中可能路径的混乱网络。
避免意大利面条代码有一个简单的规则：永远不要将箭头指向另一个分支内部。
要理解这条规则，请考虑这个例子：在美国境内的运费为 5 美元，但运往夏威夷和阿拉斯加的运费为 10 美元。国际运费也是 10 美元。

> 永远不要将箭头指向另一个分支内部。

![](img/750b92790cdabe8df976962ba8bc905d_136_1.png)

## 图 6 具有两个结果的流程图

![](img/750b92790cdabe8df976962ba8bc905d_136_2.png)

## 图 7 具有多种选择的流程图

你可能会先绘制如下流程图：

![](img/750b92790cdabe8df976962ba8bc905d_137_0.png)

现在你可能会想重复使用“运费 = 10 美元”任务：

![](img/750b92790cdabe8df976962ba8bc905d_137_1.png)

不要这样做！红色箭头指向另一个分支内部。相反，添加另一个将运费设置为 10 美元的任务，如下所示：

![](img/750b92790cdabe8df976962ba8bc905d_137_2.png)

这样不仅可以避免意大利面条代码，而且也是更好的设计。未来，国际运输的费用可能与运往阿拉斯加和夏威夷的费用不同。

![](img/750b92790cdabe8df976962ba8bc905d_138_0.png)

流程图对于直观理解算法的流程非常有用。但是，当你添加更多细节时，它们会迅速变得庞大。此时，从流程图转换为伪代码是有意义的。

计算运费的完整程序如下所示。

## ch03/shipping.py

```
##
# A program to compute shipping costs.
#
# Obtain the user input.
country = input("Enter the country: ")
state = input("Enter the state or province: ")
# Compute the shipping cost.
shippingCost = 0.0
if country == "USA":
    if state == "AK" or state == "HI": # See Section 3.7 for the or operator
        shippingCost = 10.0
    else:
        shippingCost = 5.0
else :
    shippingCost = 10.0
# Print the results.
print("Shipping cost to %s, %s: $%.2f" % (state, country, shippingCost))
```

## 程序运行

```
Enter the country: USA
Enter the state or province: VA
Shipping cost to VA, USA: $5.00
```

![](img/750b92790cdabe8df976962ba8bc905d_138_1.png)

- 22. 为一个读取 temp 值并在其小于零时打印“Frozen”的程序绘制流程图。

- 23. 右侧流程图有什么问题？

- 24. 如何修复自测 23 的流程图？

- 25. 为一个读取 x 值的程序绘制流程图。如果 x 小于零，则打印“Error”。否则，打印其平方根。

![](img/750b92790cdabe8df976962ba8bc905d_138_2.png)

