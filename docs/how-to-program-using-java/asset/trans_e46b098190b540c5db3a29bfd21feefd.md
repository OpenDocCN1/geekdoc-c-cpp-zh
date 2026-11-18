

## 示例 2 – 再探西拉的板球难题

西拉决定修改上一章中的板球调度程序，以加入用户输入。程序的工作方式与之前相同，但这次由用户交互式提供数据。

用户被要求输入今天准备打板球的鸭子数量，计算方式与之前完全相同。因此所需的更改只有：

```
import hsfj.*;
```

这告诉编译器和解释器，程序中的某些函数位于其他包中。现在可用于比赛的鸭子数量是通过合适的提示找到的：

```
System.out.print ("How many ducks want to play? ");
numDucks = Console.readInt ();
```

向用户显示提示，程序获取用户输入的数据并将其存储在numDucks变量中（该变量在之前的示例中使用过）。程序的其余部分保持不变，只是类被重新命名以与之前的示例区分开来。

```
/* CricketScheduler2.java - Cilla's improved cricket
scheduling software
Author : GPH
Date : 9th June 2003
Tested on : Linux (Red Hat 8.0), JDK 1.4.1
*/
import hsfj.*;
public class CricketScheduler2
{
public CricketScheduler2 ()
{
}

public int getNumTeams (int num, int size)
{
   return num / size;
}

public int getRemainder (int num, int size)
{
   return num % size;
}

public void printInfo (int num, int size)
{
   System.out.println ("There are " + num + " ducks available.");
   System.out.println ("This means " + getNumTeams(num, size)
   + " teams of " + size);
   System.out.println ("This leaves " + getRemainder(num, size)
   + " substitutions.");
}

public static void main (String args[])
{
   CricketScheduler2 c2=new CricketScheduler2 ();
   int numDucks;
   final int TEAMSIZE=11;
   System.out.print ("How many ducks wish to play? ");
   numDucks = Console.readInt ();
   c2.printInfo (numDucks, TEAMSIZE);
}
}
```

![](img/88ab59a8a914ad6d2054af193af2fe40_139_0.png)

### 9.1 识别并解释以下代码片段中的错误：

```
final int numCoots = 11;
System.out.print ("Enter the number of coots : ");
Console.readInt (numCoots);
```

### 9.2 修改马丁努奇先生的保护区难题（来自上一章的示例），使其接受保护区中鸭子和水鸡的数量作为命令行参数，而不是硬编码值。

### 9.3 修改你为练习9.2编写的程序，使其提示用户输入数量并交互式接受值，而不是在运行时接受。

### 9.4 修改埃尔维斯的零花钱难题（同样来自之前的示例），使程序提示用户输入姓名（以某种方式个性化程序）以及计算中使用的值。

![](img/88ab59a8a914ad6d2054af193af2fe40_139_1.png)

本章并未引入大量新的Java内容，但它介绍的概念对于允许程序与用户进行任何程度的交互至关重要。几乎没有现实世界的程序能在没有某种输入的情况下运行，无论是运行时来自命令行，执行过程中来自用户，还是来自某个文件或网络连接。因此，了解至少几种从用户获取数据的方法很重要。

命令行参数（CLAs）用于在调用程序时向其传递值，而交互式提示用于在程序执行期间获取值。命令行参数只有在用户在程序运行前知道值时才有用；如果不是这种情况，可以改用交互式输入。

处理命令行参数比处理交互式输入更容易编码，但在需要例如重复输入值、值没有固定顺序或有多个值可供输入（例如更改鸭子的名称、重量或值）的程序中，额外的努力是值得的。

本章中的一些程序变得有点复杂。确保它们产生的结果正确很重要，因此是时候暂时离开Java，简要了解程序如何以及应该如何测试了。

![](img/88ab59a8a914ad6d2054af193af2fe40_140_0.png)

## 第10章
关于测试的一些话

![](img/88ab59a8a914ad6d2054af193af2fe40_142_0.png)

你现在已经编写了第一个完整的Java程序。本书其余大部分内容将关于Java，但从许多方面来说，编写程序只是故事的一半。如果一个程序要真正有用，程序员，更重要的是，程序的预期最终用户必须对其产生的结果有信心。他们必须确定从程序中看到的结果是正确的。商业用户可能会根据他们使用的程序产生的结果做出代价高昂的商业决策，飞行员将信任其飞机上的导航系统，等等。这使我们暂时停止对Java的探讨。本章简要探讨计算机程序如何以及为什么进行测试。

阅读本章后，你应该了解所有程序应该如何测试。你应该能够为程序编写测试计划，并且也能够执行该计划。利用本章的思想，你应该能够证明你将来编写的所有Java程序都是“正确”的，并且你应该理解为什么永远不可能完全确定一个程序是完全正确的！

![](img/88ab59a8a914ad6d2054af193af2fe40_142_1.png)

编写计算机程序是一项复杂的工作，但它远不是生产可靠计算机系统可靠软件所涉及的唯一活动。我们已经看到，在编写程序之前进行彻底的分析和设计的重要性。生产可靠计算机系统的过程通常称为软件工程。软件工程一词包括广泛的活动：设计软件系统、测试软件、编写文档等，而编程只是其中很小的一部分。有些程序员自称软件工程师，以反映所涉及的任务范围；在许多组织中，程序员被期望承担一系列此类任务。编程和软件工程不是一回事。

计算机程序在现代世界无处不在。现代汽车拥有依赖极其复杂程序的系统，用于控制从汽车供暖系统到刹车的一切。客机拥有计算机化的“电传操纵”系统，几乎允许它们自行导航和飞行。任何开车或乘坐客机的人都在很大程度上信任这些计算机程序，并由此信任编写它们的程序员的技能；如果程序因产生错误结果而失败，后果可能是灾难性的。请记住，所有这些程序都曾由人类程序员编写过，而人类经常会犯错。这就是为什么所有这些程序在被允许用于任何潜在代价高昂或危险的情况之前，也都经过了非常彻底的测试。

测试程序是软件工程的另一个重要部分。为了使计算机系统真正有用，其用户必须相信系统运行正确，并且它产生的结果是正确和可靠的。测试计算机程序以确保其准确性和可靠性的过程，在许多方面比编写程序本身的过程要重要得多。

### 测试一个简单的程序

西拉最令人印象深刻的用于计算鸭子可以组成多少板球队的程序，将作为测试简单程序的示例。该程序接收想在下午打板球的鸭子数量，并显示应该有多少支队伍以及有多少只鸭子剩下，将不得不作为替补。彻底测试该程序的过程相当复杂，尽管程序本身非常小且简单。

以下是该程序：

```
/* CricketScheduler.java - Cilla's cricket scheduling software
   Author     : GPH
   Date       : 8th June 2003
   Tested on  : Linux (Red Hat 8.0), JDK 1.4.1
*/
public class CricketScheduler
{
   public int getNumTeams(int num, int size)
   {
      return num / size;
   }
   public int getRemainder (int num, int size)
   {
      return num % size;
   }
}
```

1 诚然，此程序中的错误不太可能像电传操纵系统中的错误那样造成灾难性后果，但一只错失打板球机会的愤怒水禽也不是什么愉快的事情。

