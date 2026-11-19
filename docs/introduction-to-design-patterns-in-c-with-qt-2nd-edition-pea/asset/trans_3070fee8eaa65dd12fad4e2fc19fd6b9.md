

也可能有任意多个子项，这种可疑的方法会产生严重的困难。

**注意**

一般来说，没有父对象的 QObject 应该定义在程序栈上，而带有父对象的 QObject 应该动态地在堆上创建。这有助于保证正确的销毁可以进行：栈上的对象（没有父对象）将在其作用域消除时被销毁（例如，当定义它的函数返回时，或当控制流离开定义它的块时）。然后，在销毁之前，（栈）对象会销毁其（堆）子项。

## 8.1 值和对象

C++ 类型可分为两类：值类型和对象类型。

**值类型**的实例通常相对简单，占据连续的内存空间，并且可以快速复制或比较。值类型示例：`Anything*`、`int`、`char`、`QString`、`QDate` 和 `QVariant`。

### QVariant

`QVariant` 是一种特殊的联合类型，可以容纳所有可复制的内置类型和程序员定义的类型。关于 `QVariant` 及其已支持的类型（如 `QList`、`QImage`、`QString`、`QMap`、`QHash`）的一个有趣之处在于，它们都支持隐式共享、写时复制和引用计数。这意味着按值复制、传递和返回它们的代价相对较低。有关支持类型的列表，请参见 `QMetaType::Type`；有关隐式共享如何实现的更多详细信息，请参见第 11.5 节。

任何带有 `public` 默认构造函数、复制构造函数和复制赋值运算符的类都是值类型。

另一方面，**对象类型**的实例通常更复杂并维护某种标识。对象类型很少被复制（克隆）。如果允许克隆，该操作通常代价高昂，并会产生一个与原始对象具有独立标识的新对象（图）。

`QObject` 的设计者通过将其赋值运算符和复制构造函数指定为 `private`，明确确立了“不可复制”的策略。这有效地防止编译器为 QObject 派生类生成赋值运算符和复制构造函数。这种方案的一个后果是，任何尝试按值向函数传递或从函数返回 QObject 派生类的行为都会导致编译时错误。

**提示**
在堆上创建 QList、QString、QHash、QImage 或任何其他 QVariant 相关类型从来都没有充分理由。不要这样做。让 Qt 为你处理引用计数和内存管理。

## 8.2 组合模式：父对象和子对象

根据 [Gamma95]，**组合模式**旨在通过将部分-整体层次结构表示为树状结构，来促进从更简单的（组件）部分构建更复杂的（组合）对象。必须以这样的方式实现，以便客户端不需要区分简单部分和由（即包含）更简单部分组成的更复杂部分。

图 8.2 描述了组合模式。在此图中，有两个不同的类用于描述两种角色：

- 组合对象是可以包含子项的对象。
- 组件对象是可以拥有父对象的对象。

![](img/12fdd2321a174fc4308428425c32fe0d_294_0.png)

图 8.2 组件和组合体

许多 Qt 类使用组合模式：QObject、QWidget、QTreeWidgetItem、QDomNode、QHelpContentItem、QResource。组合模式几乎可以在任何基于树的结构中找到。

在图 8.3 中，你可以看到 QObject 既是组合也是组件。你可以将整体-部分关系表达为 QObject 之间的父子关系。在这样的树中，最高级别（即最“组合”）的 QObject（即树的根）将有子项但没有父对象。最简单的 QObject（即此树的叶子节点）各有一个父对象但没有子项。客户端代码可以递归地处理树的每个节点。

![](img/12fdd2321a174fc4308428425c32fe0d_295_0.png)

图 8.3 QObject：组合和组件

为了举例说明组合模式可能的用法，让我们看看萨福克大学。1906 年，创始人 Gleason Archer 决定开始向一小群想成为律师的技工传授法律原理。他有一名秘书协助，过了一段时间，又有几位教师加入。这所新学校的组织结构图非常简单：一个由多名承担不同任务的员工组成的办公室。随着企业的发展，随着新办公室和部门的增加，结构图逐渐变得更加复杂。如今，一百多年后，法学院已与文理学院、商学院、艺术与设计学院、海外校区以及许多专业办公室合并，使得组织结构图变得相当复杂，并且预计会更加复杂。图 8.4 显示了当今萨福克大学的一个缩写和简化的子结构图。

![](img/12fdd2321a174fc4308428425c32fe0d_296_0.png)

图 8.4 萨福克大学组织结构图

此图中的每个框都是一个组件。它可能是组合，并拥有子组件，而这些子组件又可能是组合或简单组件。例如，PresidentOffice 拥有个别员工（例如，校长及其助理）和子办公室（例如，DiversityServices）。此树的叶子是组织的个别员工。

你可以使用组合模式来建模此结构。树的每个节点都可以由 orgUnit 类型的对象表示。

```
class OrgUnit : public QObject {
public:
    QString getName();
    double getSalary();
private:
    QString m_Name;
    double m_Salary;
};
```

`QObject` 的公共接口使你能够构建组织的树状表示，代码实例化一个 `OrgUnit` 然后调用 `setParent()` 将其添加到相应的子列表中。

对于树中的每个 `OrgUnit` 指针 `ouptr`，按如下方式初始化其 `m_Salary` 数据成员：

- 如果 `ouptr` 指向个别员工，则使用该员工的实际工资。
- 否则将其初始化为 0。

你可以这样实现 `getSalary()` 方法：

```
double OrgUnit::getSalary() {
    QList<OrgUnit*> childlist = findChildren<OrgUnit*>();
    double salaryTotal (m_Salary);
    if(!childlist.isEmpty())
        foreach(OrgUnit* ouptr, childlist)
            salaryTotal += ouptr->getSalary();
    return salaryTotal;
}
```

从任何特定节点调用 `getSalary()` 将返回该节点为根的子树所代表的大学部分的总工资。例如，如果 `ouptr` 指向 `University`，`ouptr->getSalary()` 返回整个大学的总工资。如果 `ouptr` 指向 `EnglishDept`，则 `ouptr->getSalary()` 返回英文系的总工资。如果 `ouptr` 指向 `ProfE`，`ouptr->getSalary()` 只返回 `ProfE` 的个人工资。

### 8.2.1 查找子项

每个 `QObject` 可以拥有无限数量的 `QObject` 子项。这些子项的地址存储在一个特殊的 `QObject` 指针容器中。3 `QObject` 有一个成员函数，返回指向宿主对象所有子对象的指针列表。该函数的原型是

```
const QObjectList& QObject::children() const
```

3 回顾：任何派生自 `QObject` 的对象都称为 `QObject`。此外，`QObject` 指针可以存储派生对象的地址。

子对象在列表中出现的顺序是（最初）它们被添加到列表的顺序。某些运行时操作可以更改该顺序。4

QObject 还提供两个名为 findChildren() 的重载（递归）函数。每个函数都返回满足特定条件的子项列表。其中一个重载形式的原型如下：

```
QList<T*> parentObj.findChildren<T>( const QString& name = QString() ) const
```

该函数返回类型为 T 且对象名等于 name 的子对象列表。如果 name 是空字符串，findChildren() 将作为类过滤器工作——返回可转换为类型 T 的所有子项的 QList 指针列表。

### 示例 8.1 src/findchildren/findchildren.cpp

```
[ . . . ]
/* Filter on Customer* */
QList<Customer*> custlist = parent.findChildren<Customer*>();
foreach (const Customer* current, custlist) {
    qDebug() << current->toString();
}
[ . . . ]
```

这是一个简单示例，因此为了使其更具现实性，请想象父对象是 SalesManager，其子列表可能包含指向 Supplier、SupportStaff 和 SalesPerson 对象的指针，而这些对象又拥有可能包含指向 Customer、TravelAgent 和其他关联对象的指针的子列表。

4 例如，提升（或降低）QWidget 子项，这在视觉上将小部件置于所有重叠的同级小部件前面（或后面）
5 第 19.7 节讨论类型转换和强制转换。

