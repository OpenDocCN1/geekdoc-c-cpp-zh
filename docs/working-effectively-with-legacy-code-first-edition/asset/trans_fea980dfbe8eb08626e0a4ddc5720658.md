
提取并覆盖 Getter 并不是我经常使用的一种技术。当对象上只有一个有问题的方法时，使用提取并覆盖调用（348）要容易得多。但是，当同一对象上有许多有问题的方法时，提取并覆盖 Getter 是更好的选择。如果你可以通过提取一个 getter 并覆盖它来消除所有这些问题，那将是一个明显的胜利。

### 步骤

- 1. 确定你需要 getter 的对象。
- 2. 将创建对象所需的所有逻辑提取到 getter 中。
- 3. 将对象的所有使用替换为对 getter 的调用，并在所有构造函数中将持有该对象的引用初始化为 null。
- 4. 将首次逻辑添加到 getter 中，以便在引用为 null 时始终构造并分配该对象给引用。
- 5. 子类化该类并覆盖 getter，以便为测试提供替代对象。

## 提取实现者

提取接口（362）是一项实用的技术，但其中有一部分很难：命名。我经常遇到这种情况：我想提取一个接口，但我想使用的名称已经是类的名称了。如果我正在使用支持重命名类和提取接口的 IDE，这很容易处理。当我不使用时，我有几种选择：

- 我可以编造一个愚蠢的名称。
- 我可以查看我需要的方法，看看它们是否是类上公共方法的子集。如果是，它们可能会为新接口提出另一个名称。

我通常不会做的一件事是在类名上加“I”前缀来为新接口命名，除非这已经是代码库中的惯例。在不熟悉的代码区域工作，一半的类型名称以 I 开头，一半不以 I 开头，这比什么都糟糕。一半的时间，当你输入类型名称时，你会出错。你要么漏掉了需要的 I，要么多加了一个 I。

> 命名是设计的关键部分。如果你选择好的名称，你会加强系统中的理解，并使其更易于使用。如果你选择糟糕的名称，你会破坏理解，并让随后的程序员生活变得痛苦不堪。

当类名非常适合作为接口名称，而我又没有自动化重构工具时，我会使用提取实现者来获得所需的分离。要提取一个类的实现者，我们通过子类化该类并将其所有具体方法下推到该子类中，将类转换为接口。以下是 C++ 中的示例：

```cpp
// ModelNode.h
class ModelNode
{
private:
    list<ModelNode *> n_interiorNodes;
    list<ModelNode *> n_exteriorNodes;
    double n_weight;
    void createSpanningLinks();
public:
    void addExteriorNode(ModelNode *newNode);
    void addInteriorNode(ModelNode *newNode);
    void colorize();
    ...
};
```

第一步是将 ModelNode 类的声明完整地复制到另一个头文件中，并将副本的名称更改为 ProductionModelNode。以下是复制类声明的一部分：

```cpp
// ProductionModelNode.h
class ProductionModelNode
{
private:
    list<ModelNode *> m_interiorNodes;
    list<ModelNode *> m_exteriorNodes;
    double m_weight;
    void createSpanningLinks();
public:
    void addExteriorNode(ModelNode *newNode);
    void addInteriorNode(ModelNode *newNode);
    virtual void colorize();
    ...
};
```

下一步是返回 ModelNode 头文件，删除所有非公共变量声明和方法声明。接下来，我们将所有剩余的公共方法设为纯虚函数（抽象）：

```cpp
// ModelNode.h
class ModelNode
{
public:
    virtual void addExteriorNode(ModelNode *newNode) = 0;
    virtual void addInteriorNode(ModelNode *newNode) = 0;
    virtual void colorize() = 0;
    ...
};
```

此时，ModelNode 是一个纯接口。它只包含抽象方法。我们使用 C++，因此还应声明一个纯虚析构函数，并在实现文件中定义它：

```cpp
// ModelNode.h
class ModelNode
{
public:
    virtual ~ModelNode() = 0;
    virtual void addExteriorNode(ModelNode *newNode) = 0;
    virtual void addInteriorNode(ModelNode *newNode) = 0;
    virtual void colorize() = 0;
    ...
};
```

```cpp
// ModelNode.cpp
ModelNode::~ModelNode()
```

现在我们返回 ProductionModelNode 类，使其继承新的接口类：

```cpp
#include "ModelNode.h"
class ProductionModelNode : public ModelNode
{
private:
    list<ModelNode *> m_interiorNodes;
    list<ModelNode *> m_exteriorNodes;
    double m_weight;
    void createSpanningLinks();
public:
    void addExteriorNode(ModelNode *newNode);
    void addInteriorNode(ModelNode *newNode);
    void colorize();
    ...
};
```

此时，ProductionModelNode 应该可以干净地编译。如果你构建系统的其余部分，你会发现人们尝试实例化 ModelNode 的地方。你可以将它们更改为创建 ProductionModelNode 而不是 ModelNode。在这个重构中，我们用另一个具体类的对象替换了一个具体类的对象的创建，因此我们并没有真正改善整体依赖情况。但是，查看这些对象创建区域并尝试找出是否可以使用工厂来进一步减少依赖是件好事。

### 步骤

- 1. 复制源类的声明。给它一个不同的名称。为你提取的类制定命名约定很有用。我经常使用前缀 Production 来指示新类是接口的生产代码前身。
- 2. 通过删除所有非公共方法和所有变量，将源类转换为接口。
- 3. 将所有剩余的公共方法设为抽象。如果你使用 C++，请确保你设为抽象的方法没有被非虚方法覆盖。
- 4. 检查接口文件中的所有导入或文件包含，看看它们是否必要。通常你可以删除其中许多。你可以依靠编译器（315）来检测这些。逐个删除，然后重新编译以查看是否需要。
- 5. 让你的生产类实现新接口。
- 6. 编译生产类，以确保接口中的所有方法签名都已实现。
- 7. 编译系统的其余部分，找到创建源类实例的所有位置。用创建新生产类来替换这些位置。
- 8. 重新编译并测试。

### 更复杂的示例

当源类在其继承层次结构中没有任何父类或子类时，提取实现者相对简单。当它有时，我们必须稍微灵活一些。图 25.2 再次显示了 ModelNode，但这次是在 Java 中，带有超类和子类：

![](img/2c3232c7e7bbc3c19011dd22ad42a873_381_0.png)

图 25.2 带有超类和子类的 ModelNode。

在这个设计中，Node、ModelNode 和 LinkageNode 都是具体类。ModelNode 使用 Node 的受保护方法。它还提供其子类 LinkageNode 使用的方法。提取实现者需要一个可以转换为接口的具体类。之后，你将拥有一个接口和一个具体类。

在这种情况下，我们可以这样做。我们可以对 Node 类执行提取实现者，将 ProductionNode 类放在继承层次结构中 Node 的下方。我们还更改继承关系，使 ModelNode 继承 ProductionNode 而不是 Node。图 25.3 显示了之后的设计外观。

接下来，我们对 ModelNode 执行提取实现者。因为 ModelNode 已经有一个子类，我们在 ModelNode 和 LinkageNode 之间引入 ProductionModelNode 到层次结构中。完成之后，我们可以让 ModelNode 接口扩展 Node，如图 25.4 所示。

![](img/2c3232c7e7bbc3c19011dd22ad42a873_382_0.png)

图 25.3 对 Node 执行提取实现者之后。
