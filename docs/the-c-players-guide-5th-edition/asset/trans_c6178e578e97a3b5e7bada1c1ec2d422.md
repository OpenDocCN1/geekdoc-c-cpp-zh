

委托可以显著提高代码片段的灵活性。它可以让你定义带有中间可替换元素的算法，并通过委托由其他方法填充。这使得它们成为 C# 工具箱中值得添加的宝贵工具。

## ACTION、FUNC 和 PREDICATE 委托

在上一节中，我们为程序定义了一个新的委托类型。这有其用途——如果你想为方法模式指定一个特定名称——但如果你策略得当，就不需要经常定义新的委托类型。基类库包含一个灵活且广泛的委托类型集合，涵盖了大多数场景。

两组泛型委托类型几乎涵盖了所有情况：Action 和 Func。每组都是一组泛型委托，而不是单个委托类型。

Action 委托的返回类型为 void。它们捕获的是方法执行任务但不产生结果的场景。最简单的一种，简单称为 Action，是任何无参数且返回类型为 void 的函数的委托，例如 `void DoSomething()`。

如果你需要一个参数，`Action<T>` 就是你想要的。它是泛型的，因此合适的变体允许你处理任何参数类型——例如，对于 `void DoSomething(string value)` 这样的方法使用 `Action<string>`。Action 有最多 16 个参数的版本，不过如果你的方法超过 16 个参数，请修改你的设计。你可以对 `void DoSomething(string message, int number, bool isFancy)` 使用 `Action<string, int, bool>`。

Func 委托（“function”的缩写）用于需要返回值的情况。`Func<TResult>` 是最简单的版本，它具有泛型返回类型（`TResult`）。用于无参数的方法。`Func<int>` 可用于 `int GetNumber()` 方法。如果你需要参数，也有相应的 Func。`Func<T, TResult>` 用于单个参数。你可以对 `double DoSomething(int number)` 使用 `Func<int, double>`。与 Action 类似，有最多 16 个参数加上返回类型的版本，且全部都是泛型。例如，`Func<string, int, bool, double>` 适用于 `double DoSomething(string message, int number, bool isFancy)`。

你可以在委托可能派上用场的任何情况下使用上述委托类型之一。我们的 `NumberDelegate` 本可以用 `Func<int, int>` 来实现。有些程序员几乎只使用这些委托类型。另一些人倾向于自己创建，以便能给它们起更具描述性的名称。

这里还值得注意的另一种委托类型是 `Predicate<T>`。谓语的数学定义是用于确定某事物是否属于某个集合的条件。`Predicate<T>` 表示一个接受泛型类型 `T` 的对象并返回 `bool` 的方法。（这使其等同于 `Func<T, bool>`。）它的定义大致如下：

```
public delegate bool Predicate<T>(T value);
```

（这也说明了如何定义泛型委托。）例如，我们可以定义 `IsEven` 和 `IsOdd` 方法，用来告诉你一个数字是否属于偶数集合或奇数集合。`Predicate<T>` 这个名称比 `Func<T, bool>` 更能揭示其预期用途，并省去你填写两个泛型类型参数的麻烦。

## MULTICASTDELEGATE 和委托链

![](img/9ce8c0e963fe8294e46e67b61b01d03b_314_0.png)

幕后，声明新的委托类型会创建从特殊类 `MulticastDelegate` 派生的新类。这个名称暗示了可以做多件事，而事实也确实如此。每个委托对象可以存储许多方法，而不仅仅是一个。这个集合称为 _委托链_。当委托被调用时，委托链中的每个方法将依次被调用。

在实践中，这很少见。（不过请参见第 37 级，其中事件利用了这种能力。）这样做至少带来一个值得注意的问题：带有多个方法的委托返回什么返回值？它无法考虑所有返回值。返回值将是最后附加的方法的返回值，忽略其余方法。如果你要将多个方法附加到多播委托，你应该只对 `void` 返回类型这样做。

将其他方法附加到委托可以使用 `+=` 或 `+` 运算符，随后使用 `-=` 或 `-` 运算符分离。例如，假设你有以下委托：

```
public delegate void Log(LogLevel level, string message);
```

你可以像这样获取一个委托类型的变量来调用具有相同参数列表和返回类型的许多方法：

```
Log logMethods = LogToConsole;
logMethods += LogToDatabase;
logMethods += LogToTextFile;
```

当你调用 `logMethods(LogLevel.Warning, "A problem happened.");` 时，它将调用所有三个方法。你也可以这样写：

```
Log logMethods = new Log(LogToConsole) + LogToDatabase + LogToTextFile;
```

如果任何方法在运行时抛出异常，其他委托方法将没有机会运行。以这种方式使用时，附加的方法不应让异常逃逸。

| 挑战 | 筛子 | 100 XP |

德尔塔加岛上居住着数字机械筛子，这是一台接受数字并将其判定为好数或坏数的机器。在古代，筛子可以由岛屿的统治者提供一个单一方法作为过滤器，使筛子能够随着领导层的更替而适应。如果你能重铸他们的数字机械筛子，委托们将授予你委托勋章。

### 目标：

- 创建一个带有 `public bool IsGood(int number)` 方法的 `Sieve` 类。该类需要一个带有委托参数的构造函数，该委托稍后可在 `IsGood` 方法中调用。提示：你可以创建自己的委托类型或使用 `Func<int, bool>`。

- 为以下情况定义带有 `int` 参数和 `bool` 返回类型的方法：（1）偶数返回 true，（2）正数返回 true，（3）10 的倍数返回 true。

- 创建一个程序，提示用户选择上述三个过滤器之一，通过将其中一个方法作为参数传递来构建一个新的 `Sieve` 实例，然后反复提示用户输入数字，并根据当前使用的过滤器显示该数字是好数还是坏数。

- 回答这个问题：描述你如何也可以使用继承和多态来解决这个问题。你觉得哪种解决方案更直接，为什么？

## 第 37 级 事件

### 速通

- 事件允许一个类通知感兴趣的观察者某事已发生，使他们能够响应或处理该事件：`public event Action ThingHappened;`
- 事件使用委托类型来指示处理程序应是什么样子。
- 触发事件如下：`ThingHappened()`，或 `ThingHappened?.Invoke();`
- 事件可以使用任何委托类型，但应避免非 `void` 返回类型。
- 其他类型可以通过提供一个方法来订阅和取消订阅事件：`something.ThingHappened += Handler;` 和 `something.ThingHappened -= Handler;`
- 不要忘记取消订阅；保持订阅状态的对象不会被垃圾回收。

### C# 事件

在 C# 中，事件是一种机制，允许一个对象通知其他对象某事已更改或发生，以便它们可以响应。

假设我们正在制作《小行星》游戏。假设我们有一个 `Ship` 类，表示飞船的概念，包括它是死是活，还有一个 `SoundEffectManager` 类，负责播放声音。我们各有一个实例。当一艘飞船爆炸时，应该播放爆炸声。我们有几种方法来处理这个问题。

如果 `Ship` 类了解 `SoundEffectManager`，它可以调用一个方法：`_soundEffectManager.PlaySound("Explosion");`。这种设计并不不合理。但如果有八个东西需要响应飞船爆炸，让 `Ship` 本身去调用所有这些不同的方法就不太合理了。随着数量的增加，设计会变得越来越糟糕。

或者，我们可以要求每个对象实现类似这样的接口：

```
public interface IExplosionHandler
{

