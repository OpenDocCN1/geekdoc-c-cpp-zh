

这些函数的默认实现相当粗糙，主要在此展示预期的语义。一个现实的类，例如，会提供一些范围检查。程序员可能会像这样使用这些“ival 类”：

```cpp
void interact(Ival_box* pb)
{
    pb->prompt(); // 提醒用户
    // ...
    int i = pb->get_value();
    if (pb->was_changed()) {
        // ... 新值；执行某些操作 ...
    }
    else {
        // ... 执行其他操作 ...
    }
}

void some_fct()
{
    unique_ptr<Ival_slider> p1 {new Ival_slider(0,5)};    // Ival_slider 派生自 Ival_box
    interact(p1.get());

    unique_ptr<Ival_dial> p2 {new Ival_dial(1,12)};
    interact(p2.get());
}
```

大多数应用代码都是像 `interact()` 那样针对（指向）普通的 `Ival_boxes` 编写的。这样，应用程序就不必知道 `Ival_box` 概念可能存在的许多变体。对这类专用类的知识被隔离在创建这些对象的相对少数几个函数中。这将用户与派生类实现的变化隔离开来。大多数代码可以完全不知道存在不同类型的 `Ival_boxes`。我使用 `unique_ptr`（§5.2.1，§34.3.1）来避免忘记 `delete` 这些 `Ival_boxes`。

为了简化讨论，我不涉及程序如何等待输入的问题。也许程序确实在 `get_value()` 中真正等待用户（例如，使用 `future` 上的 `get()`；§5.3.5.1），也许程序将 `Ival_box` 与一个事件关联并准备响应回调，或者也许程序为 `Ival_box` 生成一个线程并在之后查询该线程的状态。这些决策在用户界面系统的设计中至关重要。然而，在这里详细讨论这些只会分散对编程技术和语言设施的介绍。这里描述的设计技术和支持它们的语言设施并不特定于用户界面。它们适用于更广泛的问题范围。

不同种类的 `Ival_boxes` 被定义为派生自 `Ival_box` 的类。例如：

```cpp
class Ival_slider : public Ival_box {
private:
    // ... 定义滑块外观等的图形相关部分 ...
public:
    Ival_slider(int, int);
    int get_value() override; // 从用户获取值并将其存入 val
    void prompt() override;
};
```

`Ival_box` 的数据成员被声明为 `protected`，以便允许派生类访问。因此，`Ival_slider::get_value()` 可以将值存入 `Ival_box::val`。`protected` 成员可以从类自身的成员和派生类的成员访问，但不能被普通用户访问（参见 §20.5）。

除了 `Ival_slider`，我们还会定义 `Ival_box` 概念的其他变体。这些可以包括 `Ival_dial`，它允许你通过转动旋钮来选择值；`Flashing_Ival_slider`，当你调用其 `prompt()` 时会闪烁；以及 `Popup_Ival_slider`，它通过出现在某个显眼位置来响应 `prompt()`，从而使用户难以忽视。

我们从哪里获取图形相关部分？大多数用户界面系统都提供一个定义屏幕实体基本属性的类。因此，如果我们使用“Big Bucks Inc.”的系统，我们就必须使我们的每个 `Ival_slider`、`Ival_dial` 等类都成为某种 `BBwidget`。最简单的方法是重写我们的 `Ival_box`，使其派生自 `BBwidget`。这样，我们的所有类都将继承 `BBwidget` 的所有属性。例如，每个 `Ival_box` 都可以放置在屏幕上，遵守图形样式规则，被调整大小，被拖动等等，按照 `BBwidget` 系统设定的标准。我们的类层次结构将如下所示：

```cpp
class Ival_box : public BBwidget { /* ... */ };    // 重写以使用 BBwidget
class Ival_slider : public Ival_box { /* ... */ };
class Ival_dial : public Ival_box { /* ... */ };
class Flashing_Ival_slider : public Ival_slider { /* ... */ };
class Popup_Ival_slider : public Ival_slider { /* ... */ };
```

或者图形化地表示为：

![](img/5a770be110e10d07c9c365ae98349a20_630_0.png)

### 21.2.1.1 批评

这种设计在很多方面都工作良好，对于许多问题，这种层次结构是一个很好的解决方案。然而，有一些棘手细节可能会导致我们寻找替代设计。

我们重新思考了将 `BBwidget` 作为 `Ival_box` 的基类。这并不完全正确（即使这种风格在现实世界的系统中很常见）。使用 `BBwidget` 不是我们对 `Ival_box` 基本概念的一部分；它是一个实现细节。将 `Ival_box` 派生自 `BBwidget` 将一个实现细节提升为一级设计决策。这可能是正确的。例如，使用“Big Bucks Inc.”定义的环境可能是基于我们组织业务运作方式的关键决策。然而，如果我们还想为我们的 `Ival_boxes` 拥有来自“Imperial Bananas”、“Liberated Software”和“Compiler Whizzes”系统的实现怎么办？我们将不得不维护我们程序的四个不同版本：

```cpp
class Ival_box : public BBwidget { /* ... */ };    // BB 版本
class Ival_box : public CWwidget { /* ... */ };    // CW 版本
class Ival_box : public IBwidget { /* ... */ };    // IB 版本
class Ival_box : public LSwindow { /* ... */ };    // LS 版本
```

拥有许多版本可能会导致版本控制的噩梦。

实际上，我们不太可能找到一个简单的、连贯的两字母前缀方案。更可能的是，来自不同供应商的库位于不同的命名空间中，并对类似的概念使用不同的术语，例如 `BBwidget`、`Wizzi::control` 和 `LS::window`。但这并不影响我们的类层次结构设计讨论，因此为了简化，我忽略命名和命名空间问题。

另一个问题是每个派生类都共享在 `Ival_box` 中声明的基本数据。当然，这个数据是一个实现细节，它也悄悄地进入了我们的 `Ival_box` 接口。从实际角度来看，在许多情况下，这也是错误的数据。例如，`Ival_slider` 不需要专门存储该值。当某人执行 `get_value()` 时，可以从滑块的位置轻松计算出它。一般来说，保持两个相关但不同的数据集是惹麻烦的。迟早有人会让它们失去同步。此外，经验表明，初级程序员倾向于以不必要的方式干扰受保护的数据，从而导致维护问题。最好将数据成员保持为私有的，这样派生类的编写者就无法干扰它们。更好的是，数据应该放在派生类中，在那里可以定义以完全满足需求，并且不会 complicating 无关派生类的生活。在几乎所有情况下，受保护的接口应仅包含函数、类型和常量。

从 `BBwidget` 派生的好处是使 `BBwidget` 提供的设施可用于 `Ival_box` 的用户。不幸的是，这也意味着对类 `BBwidget` 的更改可能会迫使用户重新编译甚至重写他们的代码才能从这些更改中恢复。特别是，大多数 C++ 实现的工作方式意味着基类大小的变化需要重新编译所有派生类。

最后，我们的程序可能需要在混合环境中运行，其中不同用户界面系统的窗口共存。这种情况可能是因为两个系统以某种方式共享一个屏幕，或者因为我们的程序需要与不同系统中的用户通信。将我们的用户界面系统“硬连线”为我们唯一的 `Ival_box` 接口的唯一基类，灵活程度不足以处理这些情况。

## 21.2.2 接口继承

那么，让我们重新开始，构建一个新的类层次结构，以解决传统层次结构批评中提出的问题：

- 1. 用户界面系统应该是一个实现细节，隐藏在那些不想知道它的用户面前。
- 2. `Ival_box` 类应不包含任何数据。
- 3. 用户界面系统更改后，使用 `Ival_box` 类族的代码不应需要重新编译。
- 4. 针对不同界面系统的 `Ival_boxes` 应能够共存于我们的程序中。

