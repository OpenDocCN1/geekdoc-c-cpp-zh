

| ID | 名称 |
|---|---|
| 001 | Ziggle |
| 204 | Jones |
| 317 | Applebee |
| 801 | Worton |
| 901 | Gomez |

按 ID# 排序

| ID | 名称 |
|---|---|
| 317 | Applebee |
| 901 | Gomez |
| 204 | Jones |
| 801 | Worton |
| 001 | Ziggle |

按名称排序

图 13.1 按两个不同键排序的列表

| ID | 名称 |
|---|---|
| 001 | Applebee |
| 201 | Gomez |
| 317 | Gomez |
| 801 | Ziggle |
| 901 | Ziggle |

重复键

| ID | 名称 |
|---|---|
| 317 | Applebee |
| 901 | Gomez |
| 204 | Jones |
| 801 | Worton |
| 001 | Ziggle |

唯一键

图 13.2 带有重复键的列表和带有唯一键的列表

我们在为谁设计 ADT？我们可能是在为自己设计它，以便存入我们的类库中。我们也可能是在为他人设计它，以便在团队项目中使用。在我们的讨论中，我们混用“客户端”和“用户”这两个术语，因为我们有时认为它们指的是编写使用该类的软件的人，而非软件本身。

让我们思考一下我们可能需要对待办事项列表执行哪些操作。理想情况下，我们每天早上从一个空列表开始，并向其中添加事项。当然，列表中可能也有留存自前一天的事项。当我们完成列表中的一项任务时，我们会将其划掉。我们想检查某项是否已经在列表中。我们需要能够检查是否可以向列表中再添加一项。我们还想检查列表是否为空（我们希望如此！）。我们询问还剩下多少事情要做。我们逐一遍历列表中的每一项，寻找要做的事情。

让我们将这些观察转化为列表的操作（职责）。请注意，构造函数显而易见，因为它们由“create”引导。知识观察者显示有“get”，布尔观察者以“is”开头。同样，转换器的标识符选择揭示了它们的类型：“add”和“remove”。请注意，这是我们第一次使用迭代器，迭代器是一种允许我们一次访问结构中一个项的操作。

## 类型

## 域

类型 `List` 的每个实例都是最多包含 `MAX_LENGTH` 个组件的集合，每个组件的类型为 `ItemType`。

## 操作

- 创建一个最初为空的列表。
- 列表是否为空？
- 列表是否已满？
- 获取列表的当前长度。
- 向列表中插入一个项。
- 从列表中删除一个项。
- 项是否在列表中？
- 遍历列表，依次返回每个项。

此操作列表与我们在第 12 章中定义的 IntList ADT 所列出的操作略有不同。首先，我们在特定示例的上下文中思考了可能需要的操作。其次，我们使用了面向对象的操作形式，其中名称指示了操作到底做什么。从我们的 ADT 表示中，我们可以开始形成最终将实现 List ADT 的类的规范。

## 细化职责

让我们回过头来审视职责，对其进行细化并将其转换为函数声明。因为我们正在设计一个通用类，所以我们会提出简化的问题，以体现我们认为该类可能被使用的方式。由于该类旨在广泛使用，我们应从设计阶段起就特别关注文档。

观察者、对满列表和空列表的测试以及返回项数的操作无需进一步讨论。以下是带有适当文档的函数声明：

```
bool IsEmpty() const;
// Post: Returns true if list is empty; false otherwise

bool IsFull() const;
// Post: Returns true if list is full; false otherwise

int GetLength() const;
// Post: Returns the length of the list
```

检查某项是否在列表中的观察者必须将该项作为参数。将此方法命名为 IsThere 是合理的。

```
bool IsThere(ItemType item) const;
// Post: Returns true if item is in the list and false otherwise
```

在设计转换器时，我们必须做出一些决定。例如，我们是否允许列表中有重复项？这一选择对添加和删除项都有影响。如果我们允许重复项，那么“删除一项”是什么意思？我们只删除一个副本还是全部删除？由于本章侧重于算法，目前我们只做出一个决定，并设计算法以适应该决定。我们将在练习中探讨其他选择的影响。

我们只允许列表中有一个项的副本。这意味着删除一项只删除一个副本。但是，我们是否假设要删除的项在列表中？如果不在，这是错误吗？还是删除操作的意思是“如果存在则删除”？让我们采用最后一种含义。

我们现在将这些决定纳入方法声明的文档中。

```
void Insert(ItemType item);
// Pre: List is not full and item is not in the list
// Post: item is in the list and length has been incremented

void Delete(ItemType item);
// Post: item is not in the list
```

迭代器允许用户一次查看列表中的每一项。让我们将实现“获取下一项”职责的方法命名为 GetNextItem。列表必须跟踪在调用迭代器时要返回的下一项。它通过一个记录下一项位置的数据成员来实现这一点。构造函数将此位置初始化为 0，并在 GetNextItem 中递增。客户端可以使用列表长度来控制循环。另一种方法是提供一个名为 HasNext 的观察者，用于询问列表是否包含另一个未见过的项。让我们采用第二种方法，并在练习中探讨第一种方法。因为在 HasNext 为 false 时调用 GetNextItem 会导致错误，我们必须在文档中说明，调用 GetNextItem 时假设有可访问的项。

如果用户在迭代过程中间添加或删除一项，会发生什么？好事不会发生，你可以肯定！取决于插入或删除发生在迭代点之前还是之后，我们的迭代循环可能会跳过或重复项。

我们有几种方法来处理这种潜在的危险情况。列表可以在添加或删除项时重置当前位置来处理这种情况，或者在迭代进行时禁止转换器操作。我们在这里通过文档中的假设选择后一种选项。如果用户想要重新开始迭代，让我们提供一个 ResetList 方法来重新初始化当前位置。

```
void ResetList();
// The current position is reset to access the first item in the list
bool HasNext()
// Returns true if there is another item to be returned; false
// otherwise
```

```
ItemType GetNextItem();
// Assumptions: No transformers are called during the iteration.
// There is an item to be returned; that is, hasNext is true when
// this method is invoked
// Pre: ResetList has been called if this is not the first iteration
// Post: Returns item at the current position.
```

我们还剩下要编写的就是构造函数。

```
List();
// Constructor
// Post: Empty list has been created
```

## 数据表示

如在第 11 章中定义的一维数组是一种内置数据结构，由固定数量的同构组件组成。数组的一个用途是存储一系列值。列表则由一个值数组和一个名为 length 的整数变量组成，该变量说明数组中存储了多少个列表元素。让我们将我们的数组命名为 data。类构造用于封装 length 和值数组。根据我们之前关于 GetNextItem 的讨论，我们知道列表必须包含一个变量，指示在迭代过程中下一项在列表中的位置。由于我们使用数组，我们假设该变量将是一个整数索引。让我们将其命名为 currentPos。

在图 13.3 中，您可以看到数组从 data[0] 到 data[MAX_LENGTH-1]，但存储在数组中的列表元素从 data[0] 到 data[length-1]。数组中的位置数量是固定的，但存储其中的列表中的值数量可能会变化。

我们可以使用名为 List 的 C++ 类来在程序中表示 List ADT。对于具体的数据表示，我们使用三个项目：一个用于保存列表项的一维数组、一个存储列表当前长度的 int 变量以及一个用于迭代的 int 变量。在编译 List 类时，我们需要提供 MAX_LENGTH 和 ItemType（列表中项的类型）的定义。

```
const int MAX_LENGTH = // Maximum possible number of
                       // components needed
typedef ItemType;    // Type of each component
                       // (a simple type or the
                       // string class)
```

以下是实现 List ADT 的 List 类的完整规范。对于此实现，我们使用 MAX_LENGTH 为 100，ItemType 为 string。

![](img/072322c3be4443731901ac3fb2a79d1a_695_0.png)

图 13.3 List 类的结构

