
word list," which was a concrete concept for me to code. In the particulars of coding the operations, I employed techniques analogous to those used throughout this book.

I also successfully avoided getting frustrated, although I suppose you’ll have to take my word for that.

Before we move on, let me be clear that I have demonstrated the steps I took to get to this stage in the process of solving this problem. These are not necessarily the same steps you would take to solve this problem. The code shown above is not the best solution to the problem and is not necessarily better than what you would come up with. What I hope it demonstrates is that any problem, no matter the size, can be solved using variations of the same basic techniques used throughout this book. If you were tackling a problem twice as large as this one, or 10 times as large, it might test your patience, but you could solve it.

## 学习新的编程技能

还有一个话题要讨论。在掌握本书的问题解决技术时，你正在朝着程序员生涯之路迈出关键一步。然而，与大多数职业一样，这是一条没有终点的道路，因为你必须始终努力提升自己作为程序员的水平。与编程中的其他一切一样，你应该制定如何学习新技能和技术的计划，而不是仅仅相信你会在路上零星地学到新东西。

在本节中，我们将讨论你可能希望掌握新技能的一些领域，以及每个领域的一些系统方法。贯穿所有领域的共同点是，你必须将想要学习的内容付诸实践。这就是本书每一章都以练习结束的原因——你一直在做这些练习，对吧？阅读编程中的新想法是实际学习它们的重要第一步，但这只是第一步。要达到能够自信地在现实问题的解决方案中运用新技术的程度，你应该先在较小的合成问题中尝试该技术。请记住，我们的基本问题解决技术之一是将复杂问题分解，要么通过划分问题，要么通过暂时简化问题，使我们处理的每个状态都只有一个非平凡元素。你不想在学习解决方案中将是核心的技能的同时，试图解决一个非平凡问题，因为那样你的注意力会在两个困难问题之间分散。

## 新语言

我认为 C++ 是生产代码的优秀编程语言，并在第一章中解释了我认为它也是学习的优秀语言的原因。话虽如此，没有哪种编程语言在所有情况下都优越；因此，优秀的程序员必须学习多种语言。

### 花时间学习

尽可能，你应该在尝试用一种新语言编写生产代码之前，给自己留出时间学习该语言。如果你尝试在从未使用过的语言中解决一个非平凡问题，你很快就会违反一条重要的问题解决规则：避免沮丧。给自己设定学习一门语言的任务，并在给自己布置该语言中任何“真实”程序之前完成该任务。

当然，在现实世界中，我们有时无法完全控制项目分配的时间。任何时候，有人都可能要求我们用某种特定语言编写程序，而该请求可能伴随着一个截止日期，阻止我们在处理实际问题之前从容地学习该语言。避免遇到这种情况的最佳防御是，在绝对需要掌握它们之前就开始学习其他编程语言。调查那些你感兴趣的语言，或者那些在你职业生涯中预期会用于编程的领域所使用的语言。这是另一种情况：短期内看似时间浪费的活动，长期来看将带来丰厚回报。即使将来你发现不需要近期学习的那门语言，学习另一种语言也能提升你对已知语言的技能，因为它迫使你以新的、不同的方式思考，打破旧习惯，为你的技能和技术提供新的视角。把它看作是编程领域的交叉训练。

### 从已知开始

当你开始学习一种新的编程语言时，从定义上讲，你对它一无所知。不过，如果这不是你的第一门编程语言，那么你确实了解很多关于编程的知识。因此，学习新语言的一个良好第一步是理解你已经知道如何用另一种语言编写的代码，可以如何用新语言来编写。

如前所述，你希望通过实践来学习，而不仅仅是通过阅读。拿出你用其他语言编写的程序，用新语言重写它们。系统地研究各个语言元素，如控制语句、类、其他数据结构等等。目标是将尽可能多的先前知识迁移到新语言中。

### 调查不同之处

下一步是研究新语言有何不同。虽然两种高级编程语言可能有广泛的相似之处，但新语言中 _某些东西_ 必须是不同的，否则选择这种语言而非其他任何语言都没有理由。同样，通过实践来学习。例如，仅仅阅读一种语言的多重选择语句允许范围（而不是 C++ switch 语句的单个值），并不如实际编写有意义地使用该功能的代码对你的发展有帮助。这一步对于明显不同的语言显然很重要，但对于具有共同祖先的语言（如 C++、C# 和 Java，它们都是 C 的面向对象后代）同样重要。语法相似性可能会让你误以为自己比实际了解更多关于新语言的内容。考虑以下代码：

```
integerlistClass numberlist;
numberlist.addInteger(15);
```

如果这些行被呈现为 C++ 代码，你会理解第一行构造了一个名为 numberlist 的对象，属于名为 integerlistClass 的类，第二行在该对象上调用了 addInteger 方法。如果该类确实存在并带有一个接受 int 参数的同名方法，那么这段代码完全合理。现在假设我告诉你，这段代码是用 Java 而不是 C++ 编写的。从语法上讲，这两行没有任何非法之处。然而，在 Java 中，仅仅声明一个类对象的变量并不会实际构造该对象，因为对象变量实际上是引用——也就是说，它们的行为类似于指针。要在 Java 中执行等效步骤，正确的代码应该是：

```
integerlistClass numberlist = new integerlistClass();
numberlist.addInteger(15);
```

你可能会很快注意到 Java 和 C++ 之间的这一特定差异，但许多其他差异可能非常微妙。如果你不花时间去发现它们，它们会使在新语言中调试变得非常困难。当你扫描代码时，你内部的编程语言解释器会向你提供关于你正在阅读内容的错误信息。

### 研究编写良好的代码

我在本书中一再强调，你不应该试图通过拿别人的代码并对其进行修改来学习编程。然而，有时研究他人的代码至关重要。虽然你可以通过编写一系列原创程序来提升新语言的技能，但要达到精通水平，你会想要寻找由该语言熟练程序员编写的代码。

你不是想要“抄袭”这段代码；你不会借用这段代码来解决特定问题。相反，你查看现有代码是为了发现该语言中的“最佳实践”。查看专家程序员的代码，问问自己不仅程序员在做什么，而且为什么这么做。如果代码附带程序员的解释，那就更好了：区分风格选择和性能优势。完成这一步，你就能避免一个常见的陷阱。太多时候，程序员只会在新语言中学习足以生存的知识，
