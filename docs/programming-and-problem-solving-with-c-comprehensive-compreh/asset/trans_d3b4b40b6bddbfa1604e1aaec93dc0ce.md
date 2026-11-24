

表单。新设计继承了通用表单的所有特性，使建筑师无需重新绘制常见部分。在某些情况下，她会替换设计中现有的部分，例如，当她将接待区的门替换为比基本秘书办公室中更宽的门时。替换部分会覆盖在更通用表单中原先指定的内容。

除了各个楼层的组件之外，建筑师还可以指定所有楼层共有的特性，例如配色方案。每个楼层随后将继承这些通用属性。有时她会隐藏或删除通用属性的部分内容，例如，当她为预先由一家拥有自己企业颜色的公司租用的特定楼层定制配色方案时。

## 继承与面向对象设计过程

现在让我们考虑一下类层次结构在面向对象设计过程中是如何产生的。在问题求解阶段，我们发现需要一个现有类的变体。例如，在第14章的案例研究中，我们发现第12章的Entry类很合适，但注意到它缺少ComparedTo成员函数。我们还决定该类应有一个第二个带参数的构造函数，该构造函数以Name对象和TimeOfDay对象作为参数。

我们通过复制Entry的代码，然后使用该副本创建一个具有额外职责的新类来解决这个问题。结果是两个名为Entry的不相关的类。后来，如果我们在原始Entry类中发现一个bug，我们必须记住检查扩展类是否有相同的bug。但是，如果对原始类的修复或改进能够自动传播到任何派生类，那不是很好吗？

我们可以通过将Entry设为基类或超类，并将另一个类定义为Entry的派生类或子类来实现这一目标。例如，如果我们向Entry添加电子邮件字段和职责，继承属性会使其自动添加到所有派生类中。

- **基类（超类）** 由一个或多个派生类（其子类）扩展的类。
- **派生类（子类）** 从另一个类（其基类）派生的类。
- **继承** 一种机制，通过该机制，一个类（派生类）获得另一个类（其基类）的属性——数据和操作。

一般来说，你可以采用现有的类A（基类），并从中创建一个新类B（派生类）。派生类B继承其基类A的所有属性。特别是，为A定义的数据和操作现在也为B定义。（注意is-a关系——每个B也是一个A。）其想法是专门化类B，通常是通过向已从A继承的属性添加特定属性。要了解此过程的工作原理，让我们看一个C++示例。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_0.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_1.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_2.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_3.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_4.png)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1032_5.png)

图15.4 楼层类型层次结构

## 从另一个类派生一个类

让我们使用继承来解决Entry问题。也就是说，让我们创建一个具有ComparedTo函数和额外带参数构造函数的ExpandedEntry类。以下是新类的规范文件：

```
class ExpandedEntry : public Entry
{
public:
    ExpandedEntry(Name newName, TimeOfDay newTime);
    // Creates an ExpandedEntry object with newName as the name
    // attribute and newTime as the Entry attribute
    RelationType ComparedTo(ExpandedEntry otherEntry);
    // Post: Returns
    // BEFORE if instance's time object is earlier than entry's
    // SAME if they are identical
    // AFTER if instance's time object is later than entry's
}
```

语句`class ExpandedEntry : public Entry`表明**ExpandedEntry**是从**Entry**派生的。保留字**public**将**Entry**声明为**ExpandedEntry**的公共基类。因此，**Entry**的所有公共成员（构造函数除外）也是**ExpandedEntry**的公共成员。换句话说，**Entry**的成员函数**GetNameStr**和**GetTimeStr**也可以用于**ExpandedEntry**对象。¹ 但是，**ExpandedEntry**的公共部分通过添加**ComparedTo**函数并提供额外构造函数来专门化基类。这种关系在**图15.5**中有所展示。

图15.5显示，每个**ExpandedEntry**对象都是一个**Entry**对象，而且更多。C++使用“基类”和“派生类”术语，而不是“超类”和“子类”。“超类”和“子类”术语可能会令人困惑，因为前缀*子-*通常暗示比原始更小的东西（例如，数学集合的子集）。相比之下，子类通常比其超类“大”——也就是说，它具有更多数据和/或函数。

图15.5在标记为**GetNameStr**和**GetTimeStr**的两个椭圆之间包含箭头。因为**Entry**是**ExpandedEntry**的公共基类，并且**GetNameStr**和**GetTimeStr**未被**ExpandedEntry**重新定义，所以可供**ExpandedEntry**客户端使用的两个函数与从**Entry**继承的函数相同。我们使用相应椭圆之间的箭头来指示这一事实。（请注意在图15.5中，**Entry**的构造函数是**Entry**上的操作，而不是**ExpandedEntry**上的操作。**ExpandedEntry**类必须有自己的构造函数。）

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1034_0.png)

图15.5 ExpandedEntry类的类接口图

## ExpandedEntry类的规范

以下是添加了默认构造函数的**ExpandedEntry**类的完整文档化规范。请注意，预处理器指令

```
#include "Entry.h"
```

对于编译器验证派生类与其基类的一致性是必要的。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1035_0.png)

## ExpandedEntry类的实现

当派生类的默认构造函数没有代码时，基类的默认构造函数会自动在其位置被调用。因为ExpandedEntry中没有新的数据字段需要初始化，所以让Entry的默认构造函数为我们完成工作是合理的。但是，我们需要为新的带参数构造函数提供构造函数初始化器。我们必须获取名称和时间参数并将它们拆分，因为Entry类的构造函数将它们作为单独的值。

```
ExpandedEntry::ExpandedEntry(Name newName, TimeOfDay newTime) :
    Entry(newName.GetFirstName(), newName.GetMiddleName(),
        newName.GetLastName(), newTime.GetHours(),
        newTime.GetMinutes(), newTime.GetSeconds())
{ }
```

ComparedTo函数必须比较实例中的时间与参数中的时间。现在，我们有一个问题：我们无法从ExpandedEntry类访问Entry类中的时间字段。

在C++中，继承并不意味着无限制的访问。尽管派生类继承其基类的成员（包括私有和公共），但它不能直接访问基类的私有成员。图15.5显示变量name和time被封装在Entry类中。外部客户端代码和ExpandedEntry成员函数都不能直接引用这两个变量。如果派生类可以访问其基类的私有成员，那么任何程序员都可以编写代码来直接检查或修改私有数据，从而丧失封装的好处。

解决此问题的方法是向基类（在此例中为Entry）添加一个getter函数。然后派生类可以看到字段中的值，而无需访问它。为了使Entry尽可能广泛可用，我们应该添加两个getter函数：GetTime和GetName。

我们使用GetTime来访问实例中的时间和参数中的时间。

```
RelationType ExpandedEntry::ComparedTo(ExpandedEntry otherEntry)
{
    return (GetTime().ComparedTo(otherEntry.GetTime()));
}
```

这个简短的Return语句说明了两个重要概念。首先，函数GetTime本身应用于类实例。其次，要获取参数中的时间，必须显式地对其应用GetTime。因为我们正在向类添加getter函数，所以可以删除以字符串形式返回名称和时间的函数。用户将拥有自行格式化名称和时间的工具。

以下是修订后的Entry类的规范文件。

