

要开发一个程序来解决问题，首先分析问题，然后概述问题及解决方案的选项。接着设计算法；用高级语言编写程序指令，或对程序进行编码；并将程序输入计算机系统。

## 分析问题是该过程的第一步，也是最重要的一步。此步骤要求你执行以下操作：

- 彻底理解问题。
- 理解问题需求。需求可以包括程序是否需要与用户交互、是否操作数据、是否生成输出以及输出是什么样子。如果程序操作数据，程序员必须知道数据是什么以及它们是如何表示的。为此，你需要查看示例数据。
- 如果程序生成输出，你应该知道结果应如何生成和格式化。
- 如果问题复杂，将问题分解为子问题，并通过分析每个子问题和理解每个子问题的需求来重复步骤 1 和 2。你还需要知道子问题之间如何相互关联。

仔细分析问题后，下一步是设计算法来解决它。如果你将问题分解为子问题，则需要为每个子问题设计算法。设计算法后，必须检查其正确性。有时可以使用示例数据来完成此操作；其他时候，可能需要进行一些数学分析来测试算法的正确性。你还需要整合子问题的解决方案。

设计算法并验证其正确性后，下一步是将算法转换为高级语言。你使用文本编辑器将程序输入计算机，确保程序遵循语言的语法。为验证语法的正确性，你将代码通过编译器运行。如果编译器生成错误消息，你必须识别代码中的错误，解决它们，然后再次将代码通过编译器运行。当所有语法错误都被删除后，编译器生成机器代码（Java 中的字节码）。

最后一步是执行程序。编译器只保证程序遵循语言的语法；它不保证程序会正确运行。在执行过程中，程序可能会因逻辑错误（例如除以零）而异常终止。即使程序正常终止，它仍可能生成错误的结果。在这种情况下，你可能需要重新检查代码、算法，甚至是对问题的分析。

如果你在尝试编写编程指令之前花足够的时间彻底完成问题分析，你的整体编程体验将受益。通常，你使用笔或铅笔在纸上完成这项工作。采用这种谨慎的编程方法有许多优势。在分析良好且设计良好的程序中发现错误要容易得多。此外，经过彻底分析和精心设计的程序更容易遵循和修改。即使是经验最丰富的程序员也会花费大量时间分析问题和设计算法。

在本书中，你不仅将学习用 Java 编写程序的规则，还将学习解决问题的技巧。每一章讨论几个编程问题，每个问题都明确标记为“编程示例”。编程示例教授分析和解决问题的技巧，还能帮助你理解本章讨论的概念。为了充分受益于本书，我们建议你完成每章末尾的编程示例。

## **示例 1-1**

在此示例中，我们设计一个算法来查找矩形的周长和面积。

要查找矩形的周长和面积，你需要知道矩形的长和宽。矩形的周长和面积由以下公式给出：

```
perimeter = 2 · (length + width)
area = length · width
```

查找矩形周长和面积的算法如下：

- 1. 获取矩形的长。
- 2. 获取矩形的宽。
- 3. 使用以下公式查找周长：
   perimeter = 2 · (length + width)
- 4. 使用以下公式查找面积：
   area = length · width

## **示例 1-2**

在此示例中，我们设计一个算法来计算当地百货商店销售人员的月薪。

每个销售人员都有基本工资。销售人员还会在每月末根据以下标准获得奖金：如果销售人员在商店工作的时间不超过五年，则奖金为他或她在那里工作的每年 10 美元。如果销售人员在商店工作的时间超过五年，则奖金为他或她在那里工作的每年 20 美元。销售人员还可以根据以下方式获得额外奖金：如果销售人员当月的总销售额大于或等于 5,000 美元但小于 10,000 美元，则他或她获得销售额 3% 的佣金。如果销售人员当月的总销售额至少为 10,000 美元，则他或她获得销售额 6% 的佣金。

要计算销售人员的月薪，你需要知道基本工资、销售人员在公司工作的年数以及该销售人员当月的总销售额。假设 `baseSalary` 表示基本工资，`noOfServiceYears` 表示销售人员在商店工作的年数，`bonus` 表示奖金，`totalSales` 表示该销售人员当月的总销售额，`additionalBonus` 表示额外奖金。

你可以按以下方式确定奖金：

```
if (noOfServiceYears is less than or equal to five)
    bonus = 10 * noOfServiceYears
otherwise
    bonus = 20 * noOfServiceYears
```

接下来，你可以按以下方式确定销售人员的额外奖金：

```
if (totalSales is less than 5000)
    additionalBonus = 0
otherwise
    if (totalSales is greater than or equal to 5000 and
        totalSales is less than 10000)
        additionalBonus = totalSales * (0.03)
    otherwise
        additionalBonus = totalSales * (0.06)
```

根据上述讨论，你现在可以设计计算销售人员月薪的算法：

- 1. 获取 baseSalary。
- 2. 获取 noOfServiceYears。
- 3. 使用以下公式计算奖金：
   ```
   if (noOfServiceYears is less than or equal to five)
       bonus = 10 * noOfServiceYears
   otherwise
       bonus = 20 * noOfServiceYears
   ```
- 4. 获取 totalSales。
- 5. 使用以下公式计算额外奖金：
   ```
   if (totalSales is less than 5000)
       additionalBonus = 0
   otherwise
       if (totalSales is greater than or equal to 5000 and
           totalSales is less than 10000)
           additionalBonus = totalSales * (0.03)
       otherwise
           additionalBonus = totalSales * (0.06)
   ```
- 6. 使用以下公式计算 payCheck：
   payCheck = baseSalary + bonus + additionalBonus

## 示例 1-3

在此示例中，我们设计一个算法来玩猜数字游戏。

目标是随机生成一个大于或等于 0 且小于 100 的整数。然后，提示玩家（用户）猜测该数字。如果玩家猜对了数字，则输出适当的消息。否则，检查猜测的数字是否小于随机数。如果猜测的数字小于生成的随机数，则输出消息“你的猜测低于该数字。再猜一次！”；否则，输出消息“你的猜测高于该数字。再猜一次！”。然后，提示玩家输入另一个数字。玩家会被提示猜测随机数，直到输入正确的数字为止。

第一步是如上所述生成一个随机数。Java 提供了实现此功能的方法，将在第 5 章中讨论。假设 num 表示随机数，guess 表示玩家猜测的数字。

玩家输入猜测值后，你可以按以下方式将猜测值与随机数进行比较：

```
if (guess is equal to num)
    Print "You guessed the correct number."
otherwise
    if guess is less than num
        Print "Your guess is lower than the number. Guess again!"
    otherwise
        Print "Your guess is higher than the number. Guess again!"
```

你现在可以按以下方式设计算法：

- 1. 生成一个随机数并将其命名为 num。
- 2. 重复以下步骤，直到玩家猜中正确数字：
   a. 提示玩家输入 guess。
   b. if (guess is equal to num)
      Print "You guessed the correct number."
      otherwise
          if guess is less than num
              Print "Your guess is lower than the number. Guess again!"
          otherwise
              Print "Your guess is higher than the number. Guess again!"

在第 5 章中，我们将编写一个使用此算法来玩猜数字游戏的程序。

