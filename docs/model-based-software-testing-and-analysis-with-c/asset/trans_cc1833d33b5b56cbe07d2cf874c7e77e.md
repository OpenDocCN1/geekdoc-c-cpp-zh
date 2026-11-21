

单个模型程序。有时，将模型程序保持分离并将其作为单独的模型参数提供给 ct 会更方便、更灵活。一种常见情况是，当一个模型程序表示预期行为的模型，而其他模型程序是各种场景时。

**探针。** 在某些基于模型的测试应用中，检查 IUT 状态的某些抽象视图是否与模型状态的相应视图一致是很有用的。提供或检查该视图的操作有时称为 _探针_（或 _观察者_）。探针的主要属性是它不改变状态，也就是说，生成的状态转换是一个自环。

让我们考虑使用包模型的一个具体示例。首先，我们向包模型中添加一个名为 Probe 的新功能，该功能包含一个新的动作符号 CheckView。CheckView 动作的目的是充当探针。在状态 s 中启用的操作 CheckView(v) 通过显示包中的元素集合为 v 来提供 s 的抽象视图。该视图显然是实际状态的抽象，因为省略了各个元素的重数。

```
namespace BagModel
{
    [Feature]
    static class Probe
    {
        static Set<Set<string>> E()
        {
            return new Set<Set<string>>(Contract.content.Keys);
        }
        [Action]
        static void CheckView([Domain("E")] Set<string> elems) {
            static bool CheckViewEnabled(Set<string> elems)
            { return elems.Equals(Contract.content.Keys); }
        }
    }
}
```

**测试驱动程序。** 当向模型程序添加新操作（例如 CheckView）时，测试驱动程序可能需要进行一些调整。在这种情况下，需要修改包实现步进器以处理 CheckView 操作。可以按以下方式完成。如果模型状态的视图与实现状态的视图不一致，则会抛出异常。请注意，CheckView 操作的第一个（也是唯一一个）参数是一个表示字符串集合的术语。为了将该术语转换为值，该术语被解释为复合值，然后强制转换为字符串集合。

```
switch (a.FunctionSymbol.Name)
{
    case ("CheckView") :
        Set<string> modelView =
        (Set<string>)CompoundValue.InterpretTerm(a.Arguments[0]) ;
        Set<string> implView = new Set<string>(bag.table.Keys) ;
        if (!(modelView.Equals(implView)))
            throw new Exception("Inconsistent views of state: model:" +
            modelView + " iut:" + implView);
        return null;
    case ...
}
```

**场景。** 探针通常比其他操作检查得更频繁。对于包模型，我们可以使用名为 ProbeScenario 的 FSM 场景来表达这一点。它要求每个 Add 操作和每个 Delete 操作后面都必须跟一个 CheckView 操作。在同一场景中，我们还禁用所有查找和计数操作。

```
FSM(0,AcceptingStates(0),
    Transitions(t(0,Add(),1),t(0,Delete(),1),t(1,CheckView(),0)),
    Vocabulary("Lookup_Start","Count_Start"))
```

以下名为 AddDeleteScenario 的其他 FSM 场景要求所有 Add 操作都在所有 Delete 操作之前发生：

```
FSM(0,AcceptingStates(0,1),
    Transitions(t(0,Add(),0),t(0,Delete(),1),t(1,Delete(),1)))
```

一般来说，将整个 FSM 场景集合存储在单独的文件中，并使用 `ct` 的 `fsm` 选项尝试它们的各种组合，而无需为所有组合创建工厂方法，这可能很有用。

**运行 ct。** 让我们向 BagModel 的 Factory 类添加另一个工厂方法 `CreateModelWithProbe`，该方法通过包含 ElementRestriction 和 Probe 功能来约束包模型。

```
public static ModelProgram CreateModelWithProbe()
{
    return new LibraryModelProgram(typeof(Contract).Assembly,
        "BagModel", new Set<string>("ElementRestriction","Probe"));
}
```

图 12.6 显示了使用 `mpv` 将 CreateModelWithProbe 与 ProbeScenario 和 AddDeleteScenario 组合后的状态机的部分探索部分。

![](img/7e12713effe728945bb223d2587b52e8_230_0.png)

图 12.6. 将 CreateModelWithProbe 与 ProbeScenario 和 AddDeleteScenario 组合后的部分探索。

探针通常会增加更早发现错误的可能性。我们可以看到，通过使用将 CreateModelWithProbe 与 ProbeScenario 和 AddDeleteScenario 组合，`ct` 比以前更早地发现了有故障的包实现中的错误。

```
TestResult(I, Verdict("Failure"),
    "Inconsistent views of state: model:Set() iut:Set(\"b\")",
    Trace(
        Add("b"),
        CheckView(Set<string>("b")),
        Delete("b"),
        CheckView(Set<string>())
    )
)
```

### 12.5.2 测试执行和终止

`ct` 的两个主要选项直接控制生成的测试套件的大小，即 `runs` 和 `steps`。`runs` 的值是所需的 _测试运行_ 数量。每个测试运行都从模型程序的初始状态开始。在测试运行之间，IUT 和策略都会重置。请回顾，重置策略会重置底层模型程序。这是顶层循环的大纲：

```
int k = 0;
while (k < runs)
{
    if (!TestResultNotifier(RunTest(k))) return;
    strategy.Reset();
    stepper.Reset();
    k += 1;
}
```

测试结果通知器是一个可以在一致性测试器中设置的委托。该委托控制一致性测试器何时终止。在 `ct` 中，此委托被设置为一个函数，该函数输出测试结果，如果测试运行失败且 `ct` 的 `continueOnFailure` 选项已关闭，则返回 false，否则返回 true。每个测试结果要么写入控制台，要么如果由 `ct` 的 `logfile` 选项提供了日志文件，则写入日志文件。

**测试执行算法。** 图 12.7 显示了执行单个测试运行的算法大纲。每个单独的测试运行都从初始状态开始，并尝试生成至少包含指定数量操作的运行。

```
TestResult RunTest(int k)
{
    Sequence<Action> trace = Sequence<Action>.EmptySequence;
    Action o = null; // optional output from the stepper

    while (trace.Count < steps ||
        (!strategy.IsInAcceptingState & trace.Count < maxSteps))
    {
        if (o != null)
        {
            if (strategy.AddLast(o);
            string reason = "";
            if (strategy.IsActionEnabled(o, out reason)) //check conformance
            { strategy.DoAction(o); o = null; }
            else
                return new TestResult(k, Verdict.Failure, reason, trace);
        }
        else
        {
            Action a = strategy.SelectAction(testerActionSymbols);
            if (a == null)
            if (strategy.IsInAcceptingState)
                return new TestResult(k, Verdict.Success, "", trace);
            else
                return new TestResult(k, Verdict.Failure,
                    "Did not finish in accepting state", trace);
        }
        else
        {
            strategy.DoAction(a);
            trace = trace.AddLast(a);
            if (!internalActionSymbols.Contains(a.FunctionSymbol))
            {
                try
                {
                    o = InvokeStepper(a);
                }
                catch (Exception e)
                {
                    return new TestResult(k, Verdict.Failure, e.Message, trace);
                }
            }
        }
    }
}
```

步骤。当达到该下限时，算法尝试在不超过操作数量上限 maxSteps 的情况下达到接受状态。InvokeStepper 方法使用工作线程调用步进器在实现中执行给定操作。该线程调用步进器中的 DoAction 方法（例如，参见图 12.4）。如果调用在 `ct` 的 timeout 选项给定的时间限制内未返回，则测试运行失败。

### 12.5.3 操作分类

操作通常分为可控操作和可观察操作。`ct` 的 `observableAction` 选项用于声明操作符号是可观察的。此外，可控操作可以使用 `ct` 的 `internalAction` 选项分类为内部操作。此外，可控操作还可以使用 `ct` 的 `cleanupAction` 选项标记为清理操作。

**可控和可观察操作。** 在封闭系统中，通常假设所有操作都由测试人员控制；也就是说，所有操作符号都被假设为可控。可控操作符号也称为测试人员操作符号。测试人员操作或可控操作是具有可控操作符号的操作。这一一般规则的例外是完成操作符号，它们通常被归类为可观察，因为它们由步进器返回。具有可观察操作符号的操作称为可观察操作。可观察操作的一般处理推迟到第 16 章。

在包示例中，操作符号 LookupFinish 和 Count_Finish 是可观察的，因为相应的操作由步进器返回。但是，请注意，即使将完成操作视为可控操作，图 12.7 中的算法也将以完全相同的方式工作，因为策略不可能处于调用 SelectAction 且完成操作已启用的状态，除非步进器有故障并在应返回完成操作时返回 null。

**内部操作。** 测试人员操作通常分为两类：与 IUT 必须执行的操作相关的操作，以及与任何此类操作无关的操作。后一种情况发生在操作用于在模型或场景中进行内部选择时。此类操作称为内部操作。内部操作不会在步进器中执行，如图 12.7 中的算法所示。内部操作出现的典型情况是在测试套件中选择测试用例。例如，假设您有包示例的以下两个测试用例。第一个测试用例是添加一个 "b" 然后删除一个

