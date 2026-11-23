

```
public event EventHandler<CarInfoEventArgs> NewCarInfo;
```

委托 `EventHandler<TEventArgs>` 定义如下：

```
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs e)
where TEventArgs : EventArgs
```

用一行定义事件是 C# 的简写语法。编译器创建委托类型 `EventHandler<CarInfoEventArgs>` 的变量，并添加用于订阅和取消订阅委托的方法。简写语法的长形式如下所示。这与自动属性和完整属性非常相似。对于事件，使用 `add` 和 `remove` 关键字来向委托添加和移除处理程序：

```
private EventHandler<CarInfoEventArgs> newCarInfo;
public event EventHandler<CarInfoEventArgs> NewCarInfo
{
    add
    {
        newCarInfo += value;
    }
    remove
    {
        newCarInfo -= value;
    }
}
```

![](img/70ec1e507fa16a933b9a183760a019c9_262_0.png)

类 CarDealer 在方法 NewCar 中触发事件。使用带括号的 NewCarInfo 调用订阅到该事件的所有处理程序。请记住，如多播委托所示，被调用方法的顺序不保证。为了更好地控制处理程序方法的调用，可以使用 Delegate 类的方法 GetInvocationList() 来访问委托列表中的每个项并分别调用它们，如前所示。

在触发事件之前，有必要检查委托 NewCarInfo 是否不为 null。如果没有人订阅，则委托为 null：

```
public void NewCar(string car)
{
    Console.WriteLine("CarDealer, new car {0}", car);
    if (NewCarInfo != null)
    {
        NewCarInfo(this, new CarInfoEventArgs(car));
    }
}
```

## 事件侦听器

类 Consumer 用作事件侦听器。该类订阅 CarDealer 的事件，并定义方法 NewCarIsHere，该方法反过来满足 EventHandler<CarInfoEventArgs> 委托的要求，参数类型为 object 和 CarInfoEventArgs：

```
using System;

namespace Wrox.ProCSharp.Delegates
{
    public class Consumer
    {
        private string name;

        public Consumer(string name)
        {
            this.name = name;
        }

        public void NewCarIsHere(object sender, CarInfoEventArgs e)
        {
            Console.WriteLine("{0}: car {1} is new", name, e.Car);
        }
    }
}
```

现在事件发布者和订阅者需要连接。这是通过使用 CarDealer 的 NewCarInfo 事件并使用 += 创建订阅来完成的。消费者 michael 订阅该事件，然后是消费者 nick，接着 michael 使用 -= 取消订阅：

```
namespace Wrox.ProCSharp.Delegates
{
    class Program
    {
        static void Main()
        {
            var dealer = new CarDealer();
            var michael = new Consumer("Michael");
            dealer.NewCarInfo += michael.NewCarIsHere;
            dealer.NewCar("Mercedes");

            var nick = new Consumer("Nick");
            dealer.NewCarInfo += nick.NewCarIsHere;
            dealer.NewCar("Ferrari");

            dealer.NewCarInfo -= michael.NewCarIsHere;
            dealer.NewCar("Toyota");
        }
    }
}
```

运行应用程序，一辆 Mercedes 到达，Michael 也因订阅而收到通知。之后 Nick 注册并取消订阅，只有 Nick 收到关于新 Ferrari 的通知。然后 Michael 取消订阅，只有 Nick 收到关于 Toyota 的通知：

```
CarDealer, new Mercedes
Michael: car Mercedes is new
CarDealer, new Ferrari
Michael: car Ferrari is new
Nick: car Ferrari is new
CarDealer, new Toyota
Nick: car Toyota is new
```

## 弱事件

使用事件时，发布者和侦听器是直接连接的。这可能会导致垃圾回收问题。例如，如果侦听器不再被直接引用，发布者仍然持有一个引用。垃圾回收器无法清理侦听器的内存，因为发布者仍然持有引用并向侦听器触发事件。

可以通过使用弱事件模式并将 WeakEventManager 作为发布者和侦听器之间的中介来解决这种强连接。

前面以 CarDealer 作为发布者、Consumer 作为侦听器的示例在以下部分中已修改为使用弱事件模式。

## 弱事件管理器

要使用弱事件，需要创建一个从 WeakEventManager 派生的类。WeakEventManager 定义在程序集 WindowsBase 的命名空间 System.Windows 中。

类 WeakCarInfoEventManager 是弱事件管理器类，用于管理 NewCarInfo 事件中发布者和侦听器之间的连接。该类实现单例模式，因此只创建一个实例。静态属性 CurrentManager 在不存在时创建 WeakCarInfoEventManager 类型的对象，并返回对其的引用。使用 WeakCarInfoEventManager.CurrentManager 从 WeakCarInfoEventManager 访问单例对象。

使用弱事件模式时，弱事件管理器类需要静态方法 AddListener() 和 RemoveListener()。侦听器使用这些方法连接和断开发布者的事件，而不是直接使用发布者的事件。侦听器还需要实现稍后所示的接口 IWeakEventListener。使用 AddListener() 和 RemoveListener() 方法时，会调用基类 WeakEventManager 的方法来添加和移除侦听器。

使用 WeakCarInfoEventManager 类时，还需要重写基类的 StartListening() 和 StopListening() 方法。添加第一个侦听器时调用 StartListening()，移除最后一个侦听器时调用 StopListening()。StartListening() 和 StopListening() 从弱事件管理器发布和取消订阅方法，以侦听和取消侦听发布者。如果弱事件管理器类需要连接到不同的发布者类型，可以在进行强制转换之前检查源对象的类型信息。然后通过调用基类的 DeliverEvent() 方法将事件转发给侦听器，该方法反过来调用侦听器中 IWeakEventListener 接口的 ReceiveWeakEvent() 方法：

```
using System.Windows;

namespace Wrox.ProCSharp.Delegates
{
    public class WeakCarInfoEventManager: WeakEventManager
    {
        public static void AddListener(object source, IWeakEventListener listener)
        {
            CurrentManager.ProtectedAddListener(source, listener);
        }

        public static void RemoveListener(object source,
            IWeakEventListener listener)
        {
            CurrentManager.ProtectedRemoveListener(source, listener);
        }

        public static WeakCarInfoEventManager CurrentManager
        {
            get
            {
                WeakCarInfoEventManager manager =
                    GetCurrentManager(typeof(WeakCarInfoEventManager))
                        as WeakCarInfoEventManager;
                if (manager == null)
                {
                    manager = new WeakCarInfoEventManager();
                    SetCurrentManager(typeof(WeakCarInfoEventManager), manager);
                }
                return manager;
            }
        }
        protected override void StartListening(object source)
        {
            (source as CarDealer).NewCarInfo += CarDealer_NewCarInfo;
        }
        void CarDealer_NewCarInfo(object sender, CarInfoEventArgs e)
        {
            DeliverEvent(sender, e);
        }
        protected override void StopListening(object source)
        {
            (source as CarDealer).NewCarInfo -= CarDealer_NewCarInfo;
        }
    }
}
```

*代码片段 WeakEventsSample/WeakCarInfoEventManager.cs*

> WPF 利用弱事件模式使用事件管理器类 CollectionChangedEventManager、CurrentChangedEventManager、CurrentChangingEventManager、PropertyChangedEventManager、DataChangedEventManager 和 LostFocusEventManager。

对于发布者类 CarDealer，无需更改任何内容。它与之前的实现相同。

### 事件侦听器

侦听器需要更改为实现接口 IWeakEventListener。该接口定义方法 ReceiveWeakEvent()，当事件到达时由弱事件管理器调用。在方法实现中，应从事件调用的方法被调用，即 NewCarIsHere()。

```
using System;
using System.Windows;
namespace Wrox.ProCSharp.Delegates
{
    public class Consumer : IWeakEventListener
    {
        private string name;
        public Consumer(string name)
        {
            this.name = name;
        }
```

