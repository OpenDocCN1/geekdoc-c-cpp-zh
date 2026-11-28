

```
void HandleShipExploded();
}
```

SoundEffectManager 可以实现此接口并播放正确的声音。其他七个对象可以做类似的事情。**Ship** 类可以拥有一个 **IExplosionHandler** 对象列表，并在船只爆炸后调用它们的 **HandleShipExploded** 方法。**Ship** 的一个片段可能如下所示：

```
public class Ship
{
    private List<IExplosionHandler> _handlers = new List<IExplosionHandler>();

    public void AddExplosionHandler(IExplosionHandler newHandler) =>
        _handlers.Add(newHandler);

    private void TellHandlersAboutExplosion()
    {
        foreach (IExplosionHandler handler in _handlers)
            handler.HandleShipExploded();
    }
}
```

**Ship** 内部的某些内容需要识别船只已爆炸并调用 **TellHandlersAboutExplosion**。

这种设置的好处是，船不需要知道所有八个处理程序的独特方面。这些对象通过调用 **AddExplosionHandler** 来设置接收通知。

C# 提供了一种基于此方法的机制，使事情变得非常简单：**事件**。任何类都可以将事件作为成员创建，类似于创建属性和方法。任何其他有兴趣对事件做出反应的对象——一个 **监听器** 或 **观察者**——都可以订阅事件，以便在事件发生时收到通知。拥有事件的类随后可以在合适的时候 **引发** 或 **触发** 事件，导致每个侦听器的处理程序运行。

定义事件如下所示：

```
public class Ship
{
    public event Action? ShipExploded;

    // The rest of the ship's members are defined here.
}
```

定义事件使用 **event** 关键字，后跟委托类型，然后是其名称。与其他每种成员类型一样，您可以向事件添加可访问性修饰符，如我们在此处使用 **public** 所示。事件通常是公共的。

从许多方面来看，声明事件类似于自动属性。在幕后，会创建一个委托对象作为此事件的支持字段。在上述情况下，此委托的类型将是 **Action?**（无参数和 **void** 返回类型，并允许 **null**），因为这是事件声明所命名的类型。

当 **Ship** 类检测到爆炸时，它将引发或触发此事件，如下所示：

```
public class Ship
{
    public event Action? ShipExploded;

    public int Health { get; private set; }

    public void TakeDamage(int amount)
    {
        Health -= amount;
        if (Health <= 0)
            ShipExploded();
    }
}
```

这会通知侦听器事件已发生，允许它们响应运行代码。

或者，我们可以使用 **Invoke** 方法：

```
if (Health <= 0)
    ShipExploded.Invoke();
```

现在让我们看看侦听器的一方。如果我们希望 **SoundEffectManager** 响应船只爆炸，我们定义一个与事件委托类型匹配的方法。在此情况下，该类型是 **Action**，它具有 **void** 返回类型且没有参数。此方法可以随意命名，但以 **On** 或 **Handle** 开头的名称都很常见：

```
public class SoundEffectManager
{
    private void OnShipExploded() => PlaySound("Explosion");

    public void PlaySound(string name) { ... }
}
```

接下来，我们需要将此方法附加到事件。我们可以在构造函数中执行此操作：

```
public SoundEffectManager(Ship ship)
{
    ship.ShipExploded += OnShipExploded;
}
```

这会将 **OnShipExploded** 方法 *附加* 或 *订阅* 到事件，确保在事件触发时将调用它。

完成后，您可以像这样 *分离* 或 *取消订阅* 事件：

```
ship.ShipExploded -= OnShipExploded;
```

事件的好处非常显著。声明事件的对象不必了解响应它的每个对象的详细信息。每个处理程序使用其一个方法订阅事件，其余一切均会自动处理。此外，与我们的接口方法不同，响应事件的对象不需要实现任何特定接口。他们可以随意命名其事件处理程序，只要对他们有意义即可。

## 带参数的事件

上面的代码使用了 **Action**，它没有参数。但是，事件可以通过使用包含参数的委托类型，将数据作为参数提供给其侦听器。例如，我们可以使用以下内容报告爆炸位置：

```
public class Ship
{
    public event Action<Point>? ShipExploded;

    public int Health { get; private set; }
    public Point Location { get; private set; } = new Point(0, 0);
    public void TakeDamage(int amount)
    {
        Health -= amount;
        if (Health <= 0)
            ShipExploded(Location);
    }
}
```

这样一来，观察者将使用带有 **Point** 参数的方法订阅。然后它使用该参数来决定如何响应。

```
public class SoundEffectManager
{
    private void OnShipExploded(Point location) =>
        PlaySound("Explosion", CalculateVolume(location));
    public SoundEffectManager(Ship ship)
    {
        ship.ShipExploded += OnShipExploded;
    }
    public void PlaySound(string name, float volume) { ... }
    private float CalculateVolume(Point location) { ... }
    // ...
}
```

## 空事件

如果没有任何内容订阅事件，则事件可能为 null。我们之前的示例忽略了这种可能性，这是危险的。我们应该检查事件是否为 null，或者通过始终至少为其提供一个事件处理程序来确保它永远不会为 null。第一种选择更常见，可以通过在引发事件之前简单地检查 null 来完成：

```
if (Health <= 0)
    ShipExploded?.Invoke();
```

第二种选择比较棘手：确保事件始终至少有一个处理程序。在创建对象时，我们很少知道有效的处理程序。那会在以后。如果我们想确保事件永远不会为 null，我们需要添加一个虚拟的不执行任何操作的处理程序。您可以想象在类中创建一个私有 **DoNothing** 方法，但这不太优雅。更常见的替代方案是使用 lambda 表达式——这是第 38 级的主题。我将在此向您展示，尽管目前可能还不明白：

```
public event Action ShipExploded = () => {}; // Uses lambdas from Level 38.
```

此初始化程序确保 **ShipExploded** 不会为 null，我们可以将事件类型从 **Action?** 更改为 **Action**。这会带来代价：每次引发事件时，此空方法都会运行。

根据我的经验，更多人会允许事件为 null，然后在引发事件时检查 null。但第二种方法仍然会出现。

## 事件泄漏

如第 14 级所见，垃圾回收器通常在堆对象不再可用时很好地清理它们。被其他对象引用的任何对象都将保持活动状态。这对事件有影响。支持事件的委托将保留对订阅它的任何对象的引用。这意味着，如果唯一持有对象的是事件订阅，该对象也可以存活。通常，某些东西应该保持活动状态，除了事件之外，其他东西也会对其有引用。如果对象仅因为事件订阅而意外存活，则称为事件泄漏或事件内存泄漏。

当对象生命周期结束时，它必须取消订阅其订阅的任何事件，否则将不会被垃圾回收。（至少在拥有事件的对象也销毁之前不会。）

处理此问题有很多方法。一种方法——一种相当糟糕的方法——是忽略它。只有在开始内存不足或所有多余的事件处理导致程序运行缓慢时，这才真正重要。对于微小的短寿命程序，这可能不是大问题。处理它更安全，但有时做正确的成本不值得麻烦。

常见的解决方案是创建一个 Cleanup 方法（或选择您喜欢的名称）来取消订阅之前订阅的任何事件。当对象需要销毁时，调用 Cleanup 方法。

该想法的一个小变体是将该方法命名为 Dispose 并使您的对象实现 IDisposable。这是在第 47 级中更深入地介绍的主题。几种 C# 机制会自动调用此类 Dispose 方法，但在其他情况下，您仍然需要自己调用它。

## EVENTHANDLER 及其相关内容

将各种 Action 委托与事件一起使用很常见，但另一种常见选择是 EventHandler（System 命名空间），其定义大致如下：

```
public delegate void EventHandler(object sender, EventArgs e);
```

它有两个参数。sender 是事件的源。此参数使订阅者可以轻松地将其处理程序连接到许多源对象，同时仍然知道哪个对象引发了事件。EventArgs 提供有关事件的其他数据。严格来说，EventArgs 几乎不做任何事情。它在 object 之外定义的唯一内容是一个静态 EventArgs.Empty 对象，用于事件没有有意义的其他数据时。但是，EventArgs 旨在用作更专业类的基类。从 EventArgs 派生的类可以包含与事件相关的其他数据。

或者，EventHandler<TEventArgs> 是一个泛型委托，允许您要求特定的 EventArgs 派生类。如果您始终期望特定的 EventArgs 基类，这将确保类型正确。

要使用此功能，首先定义您自己的从 EventArgs 派生的类。例如：

```
public class ExplosionEventArgs : EventArgs
{
    public Point Location { get; }
    public ExplosionEventArgs(Point location) => Location = location;
}
```

将您的事件更改为使用此新类：

