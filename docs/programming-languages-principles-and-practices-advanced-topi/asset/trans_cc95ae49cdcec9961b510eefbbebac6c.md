

如果我们在消息列表中选择 > 运算符，将看到以下代码：

```
> aMagnitude
"Answer true if the receiver is greater
than aMagnitude, else answer false."
^self implementedBySubclass
```

虽然 max: 的实现代码很简单直接，但 > 运算符的代码至少可以说有些不寻常。它并未告诉我们两个大小将如何比较，反而似乎将责任推给了一个未指定的子类。尽管如此，面向对象继承和多态的大部分威力都体现在这段代码中。我们现在来解释原因。

方法 Magnitude>>max: 已经完整且完备；只要子类（无论是内置的还是新建的）实现了 > 运算符，它们就永远不需要实现它。这是如何工作的？例如，当用两个分数运行表达式 x max: y 时，Smalltalk 首先在接收器对象的类（Fraction）中查找对应该消息的方法。在 Fraction 中未找到该方法后，Smalltalk 会向上移动到其父类 Number，查找再次失败。最终，在 Number 的父类 Magnitude 类中找到了匹配的方法。当方法 Magnitude>>max: 被调用时，符号 self 和 aMagnitude 实际上仍然绑定到两个分数对象。因此，查找与 > 运算符对应的方法的过程再次从 Fraction 类开始。Smalltalk 将在该类中找到比较两个分数对象的适当方法定义，一切都会正常工作。

在探讨如何定义一个新的具体大小类之前，让我们先看看 Fraction 类中的一些代码作为示例。该类的代码展示了，其中包括，分数的分子和分母的实例变量、返回或修改这些值的实例方法、用于分数的 > 运算符，以及用于实例化分数的类方法。可以通过在浏览器中间窗格中选择 Class 单选按钮来查看类方法。以下是这些资源的代码：

```
Number subclass: #Fraction
instanceVariableNames: 'numerator denominator'
classVariableNames: ''
poolDictionaries: ''

numerator: n denominator: d
"(Class method.) Answer an instance of class
Fraction and initialize the numerator and denominator
instance variables to n and d respectively."
^self basicNew numerator: n denominator: d

numerator: n denominator: d
"(Instance method.) Answer the receiver.
The numerator and denominator of the receiver
are set to the n and d arguments respectively."
numerator := n.
denominator := d.
^self

denominator
"Answer the denominator of the receiver."
^denominator

numerator
"Answer the numerator of the receiver."
^numerator

> aFraction
"Answer true if the receiver is greater
than aFraction, else answer false."
^(numerator * aFraction denominator) > (denominator * aFraction numerator)

printOn: aStream
"Append the ASCII representation of
the receiver to aStream."
numerator printOn: aStream.
aStream nextPut: $/.
denominator printOn: aStream
```

请注意，在 > 方法中，接收器对象的分子和分母可以通过提及实例变量名直接访问。然而，参数对象的分子和分母只能通过向其发送相应的消息来访问。还要注意，Fraction 类中的 > 方法再次使用了 > 运算符（多态地），这次是用于表示分子和分母乘积的数字。printOn: 方法也是如此，它会再次使用分子和分母运行。最后，该类包含两个名为 numerator:denominator: 的方法。其中一个是类方法，用于实例化一个 Fraction。另一个是实例方法，用于将现有 Fraction 对象的实例变量重置为新值。在多态的另一个有趣示例中，类方法会调用同名的实例方法！

现在我们可以在转录窗口中编写代码来创建两个分数并找出两者中较大的一个：

```
| onehalf twoThirds |
onehalf := Fraction numerator: 1 denominator: 2. "Create two fractions"
twoThirds := Fraction numerator: 2 denominator: 3.
(onehalf max: twoThirds) printString "Returns '2/3'"
```

我们已经考察了 > 运算符的两个定义，一个是抽象的（在 Magnitude 类中，实现被推迟），另一个是具体的（在 Fraction 类中，实现已实现）。它们是多态的，因为它们具有相同的名称，但在不同的类中被不同地定义。Magnitude 类中的 > 实例仅用于支持在 Magnitude>>max: 中使用比较，而 Fraction 类中的 > 实例则专门用于为分数实现该行为。同样，Smalltalk 在 Object 类中定位分数的 printString 方法，该方法反过来将 printOn: 消息返回给分数对象以构建其字符串表示。当向对象发送消息时，Smalltalk 将消息名称绑定到在前面描述的搜索过程中找到的适当方法。基于接收器对象的类将消息动态或运行时绑定到方法，可能是组织面向对象系统中代码以供重用的最重要关键。

既然我们已经了解了 Smalltalk 的大小类是如何协同工作的，现在就可以添加一个自己的类了。Smalltalk 没有内置的复数类，因此我们定义了一个新类 Complex，作为 Number 的子类。这样做将使我们受益于继承 Number 和 Magnitude 中所有已实现的方法，同时也要求我们实现几个标记为由子类实现的方法。不过，在这样做之前，让我们先通过想象下面的会话来预期新类的一些行为，该会话创建两个复数并在转录窗口中显示它们的乘积：

```
| c1 c2 c3 |
c1 := Complex realPart: 3.0 imaginaryPart: 2.5.
c2 := Complex realPart: 6.0 imaginaryPart: 4.5.
c3 := c1 * c2.
Transcript nextPutAll: (c3 printString); cr
69.75496.01
```

我们首先选择 Number 类，然后在 Classes 菜单中选择 Add Subclass 选项。这允许程序员为新类命名，并开始在底部窗格中显示的模板中输入有关其实例变量的信息。有两个实例变量，realPart 和 imaginaryPart。添加它们之后，我们通过选择菜单选项 File/Save 来编译代码。接下来，我们在中间窗格中选择 Class 单选按钮，并选择菜单选项 Methods/New Method 来定义一个用于实例化复数的类方法。该方法的代码，在底部窗格的方法模板中输入，与前面显示的 Fraction 类中的类方法代码类似。接下来，我们定义两个与实例变量同名的实例方法。这些方法应分别返回这些变量的值。正如您所看到的，除了 self 之外的 Smalltalk 对象用户不能在不向该对象发送消息的情况下访问其实例变量。

剩下的唯一工作就是填充该类应实现的其余方法的代码。这可以通过逐个添加方法、编译它们并测试它们来逐步完成。完整的方法集在 Magnitude 和 Number 类中列出。虽然这些方法数量令人望而生畏，但其中许多已经用更基本的操作（如算术和比较）实现了。在我们提供这些方法后，可能就完成了 90%。代码重用在这里带来了巨大的好处！

我们通过展示 Complex 类的属性代码、前面为 Fraction 类展示的方法类型，以及 > 和 * 运算符（分别首次出现在 Magnitude 和 Number 类中）来结束本小节。

