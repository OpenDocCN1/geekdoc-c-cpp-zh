

![](img/7e12713effe728945bb223d2587b52e8_254_0.png)

图 14.14. 图 14.12 中命令模型程序与图 14.13 中有限状态机的组合。状态上的标签显示 cmd 的值。

![](img/7e12713effe728945bb223d2587b52e8_254_1.png)

```
FSM("Inactive", AcceptingStates ("Active"),
Transitions(t ("Inactive",ReqSetup(),"Activating"),
t ("Activating",ResSetup(____,STATUS("Cancelled")),"Inactive"),
t ("Activating",ResSetup(____,STATUS("Completed")),"Active"),
t ("Active",ReqWork(),"Active"),
t ("Active",ResWork(),"Active"))
```

图 14.15. 设置模型程序。

## 14.2.6 组合特性

让我们现在考虑所有特性的组合。我们还需要一些场景来限制参数域，以便组合的模型程序可被探索。我们考虑图 14.16 中所示的两个场景。

场景 `CreditScenario` 描述了一个客户端，它始终使用最小可用请求 ID，并在发送请求时申请两个信用额度。该场景还将请求数量限制为三个。此外，该场景描述了一个“慷慨”的服务器，它始终向客户端授予最大数量的信用额度。请注意，此场景模型程序是信用模型程序的依赖特性，因此不能独立于它进行探索。

第二个场景，称为 `CancelScenario`，描述了一个客户端，它仅取消最后发送的请求，并且仅当有多个请求待处理时才取消。此场景也是示例协议模型的依赖特性，因为它引用了取消模型程序的状态。

图 14.16 中所有特性与场景组合的示例协议模型的完整探索如图 14.17 所示。注意特性如何通过同步对共享符号的操作进行交互。组合模型程序的允许操作轨迹属于各个模型程序轨迹的交集。

有效操作轨迹如图 14.18 所示。在此轨迹中，所有请求均已完成，尽管请求 1 已由客户端取消。响应操作中的状态字段来自取消模型程序，而允许的消息 ID 来自信用模型程序。设置必须先于工作的事实是由于设置模型程序。在状态 2 中，信用模型程序的窗口是集合 {3, 4, 5, 6}，所有映射值状态变量均为空映射。如果我们删除服务器始终授予最大信用额度的限制，我们将获得一个表示给定客户端行为下所有有效服务器行为的状态转换图。该状态图将有 24 个状态和 62 个转换。每个有效轨迹的最终状态将具有等于 {3}、{3, 4}、{3, 4, 5} 或 {3, 4, 5, 6} 中某个集合的信用窗口，具体取决于服务器在响应中实际授予的信用额度数量。

为了对行为进行可视验证，将探索的状态空间大小限制在完整状态空间的一小部分是有用的。但是，如果客户端由测试人员控制且服务器仅由测试人员观察，则不应限制服务器的行为，以便将组合用作测试 oracle。限制组合中的可观察行为可能导致测试期间出现假阴性。使用可观察操作进行测试是第 16 章的主题。

```
namespace SP
{
    [Feature]
    public static class CreditScenario
    {
        static readonly Set<int> C = new Set<int>(2);
        static Set<int> M()
        {
            if (Credits.window.IsEmpty)
                return Set<int>.EmptySet;
            else
                return new Set<int>(Credits.window.Minimum());
        }

        [Action("*RegSetup(m, c)")]
        [Action("*ReqWork(m, c)")]
        static void Reg([Domain("M*")]int m, [Domain("*C")]int c) { }
        static bool RegEnabled(int m) { return m < 3; }

        [Action("*ResSetup(m, c)")]
        [Action("*ReqWork(m, c)")]
        static void Res(int m, int c) {}
        static bool ResEnabled(int m, int c)
        {
            return Credits.requests.ContainsKey(m) &&
                   Credits.requests[m] == c;
        }
    }

    [Feature]
    public static class CancelScenario
    {
        static Set<int> M()
        {
            if (Cancellation.mode.Keys.Count < 2)
                return Set<int>.EmptySet;
            else
                return new Set<int>(Cancellation.mode.Keys.Minimum());
        }

        [Action]
        static void Cancel([Domain("M*")]int m) { }
        static bool CancelEnabled(int m)
        {
            return Cancellation.mode[m] == Mode.Sent;
        }
    }
}
```

图 14.16. 用于与协议特性组合的两个场景。

![](img/7e12713effe728945bb223d2587b52e8_257_0.png)

图 14.17. 包含图 14.16 中场景的示例协议模型的完整探索。

![](img/7e12713effe728945bb223d2587b52e8_257_1.png)

图 14.18. 图 14.17 中的有效操作轨迹。

## 14.3 模型程序组合的属性

回顾第 7.3 节，在组合下，模型程序为共享操作同步步骤，并交错不在其共同操作词汇表中的操作。我们现在更详细地描述操作是如何组合的，同时考虑操作符号和参数，包括占位符 _（下划线）。请记住，在组合操作时考虑的是操作（术语），而不是操作方法（C# 代码）。

当组合模型程序的操作词汇表相同时，有时更容易推理组合的属性。为此，我们使用一个简单的转换。非共享操作的交错效果是通过将不在词汇表中的操作视为自环来实现的。我们将模型程序 M 相对于一组操作符号 a1, ..., ak 转换为称为 M 对 a1, ..., ak 的循环扩展的新模型程序，如下所示。对于 M 的操作词汇表中不在其中的每个操作符号 a1，添加一个针对 a1 的平凡守护更新规则，其启用条件为 true，且其更新规则不产生任何状态更新，即，每个符号为 a1 的操作在 M 的所有状态中都产生一个自环。实际上，此转换并未显式执行，而是内置于模型程序的乘积操作中。

例如，考虑图 14.15 中的设置模型程序。设置模型程序对 Cancel 的循环扩展，称为 SetupC，具有额外的循环转换：

```
t("Inactive", Cancel(), "Inactive")
t("Activating", Cancel(), "Activating")
t("Active", Cancel(), "Active")
```

操作（符号）的元数是它所采用的参数或参数数量。在描述模型程序时，通常方便省略其守护更新规则未引用的操作的尾随参数。例如，在示例协议模型中，取消操作的元数为一，请求操作的元数为二，响应操作的元数为三。给定元数为 k 的操作符号 f，我们经常使用缩写形式 f(i1,...,ii)（其中 0 ≤ i ≤ k）来表示术语 f(i1,...,ii, _, ..., _)，其中带有 k − i 个尾随下划线（称为占位符）。例如，Cancel() 表示 Cancel(_)。带有占位符的操作实例是将其中一些（或没有）占位符替换为具体值的结果。带有占位符的轨迹是带有占位符的操作序列，而带有占位符的轨迹的实例是其中一些占位符的实例化。我们经常说轨迹，意指可能包含占位符的轨迹。当操作或轨迹没有占位符时，我们说它是 *具体*。如果模型程序的轨迹有占位符，那么它的任何实例也是该模型程序的轨迹，因为占位符表明相应的参数相对于此模型程序没有行为意义。

1 从形式上讲，每个占位符的出现都表示一个新的逻辑变量。没有逻辑变量的术语称为“基项”。

```
ReqSetup(), ResSetup(__,STATUS("Completed")), ReqWork()
```

是设置模型程序的轨迹，而

```
ReqSetup(), ResSetup(), ReqWork()
```

则不是，因为它的以下实例不是设置模型程序的轨迹。

```
ReqSetup(), ResSetup(__,STATUS("Cancelled")), ReqWork()
```

两个轨迹 *匹配* 如果它们有一个共同实例。请注意，两个没有占位符的轨迹当且仅当它们相等时才匹配。例如，轨迹

```
ReqSetup(1,2), ResSetup(1,_,STATUS("Completed")), ReqWork(_,3)
```

是轨迹

```
ReqSetup(1), ResSetup(__,STATUS("Completed")), ReqWork()
```

的实例²，也是轨迹

```
ReqSetup(_,2), ResSetup(1), ReqWork(_,3)
```

的实例。请注意，上述轨迹都不是 *具体*。

### 14.3.1 轨迹交集

M1 × M2 的一个所需属性是，M1 × M2 的所有轨迹集合是 M1 对 A2 的循环扩展（称为 M1′）的所有轨迹集合与 M2 对 A1 的循环扩展（称为 M2′）的轨迹集合的交集。此属性之所以重要，是因为它使得可以在以下意义上对轨迹进行组合推理。如果 M1′ 的所有轨迹都满足属性 p，且 M2′ 的所有轨迹都满足属性 q，那么 M1 × M2 的所有轨迹都同时满足属性 p 和 q。轨迹交集属性成立的一个充分条件是 M1 和 M2 不共享任何状态变量。

让 M1 成为图 14.15 中的设置模型程序，让 M2 成为图 14.7 中的取消模型程序。首先，让我们看看模型程序 M1 × M2 是如何构建的。M1 × M2 的状态变量是 M1 和 M2 的状态变量的并集。让我们称 M1 的状态变量为 setMode；它可以取三个值之一

² 事实上，它是两个轨迹的 *最一般公共实例*；即，两个轨迹的任何其他实例也是最一般公共实例的实例。

