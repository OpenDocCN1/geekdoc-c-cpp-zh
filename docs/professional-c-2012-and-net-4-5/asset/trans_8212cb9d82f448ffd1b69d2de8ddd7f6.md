

```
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
```

现在事件发布者和订阅者需要建立连接。这是通过使用 CarDealer 的 NewCarInfo 事件并使用 += 创建订阅来完成的。消费者迈克尔订阅该事件，然后是消费者塞巴斯蒂安，接着迈克尔使用 -= 取消订阅（代码文件 EventsSample/Program.cs）：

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
            dealer.NewCar("Ferrari");
            var sebastian = new Consumer("Sebastian");
            dealer.NewCarInfo += sebastian.NewCarIsHere;
            dealer.NewCar("Mercedes");
            dealer.NewCarInfo -= michael.NewCarIsHere;
            dealer.NewCar("Red Bull Racing");
        }
    }
}
```

运行应用程序，一辆 Ferrari 到达，迈克尔收到了通知。之后塞巴斯蒂安也注册了订阅，因此迈克尔和塞巴斯蒂安都得知了新的 Mercedes。然后迈克尔取消订阅，只有塞巴斯蒂安得知了 Red Bull：

```
CarDealer: new car Ferrari
Michael: car Ferrari is new
CarDealer: new car Mercedes
Michael: car Mercedes is new
Sebastian: car Mercedes is new
CarDealer: new car Red Bull
Sebastian: car Red Bull is new
```

## 弱事件

使用事件时，发布者和监听器是直接连接的。这可能会导致垃圾回收的问题。例如，如果监听器不再被直接引用，发布者仍然持有对它的引用。垃圾回收器无法清理监听器的内存，因为发布者仍然持有引用并向监听器触发事件。

这种强连接可以通过使用弱事件模式，并将 WeakEventManager 作为发布者和监听器之间的中介来解决。

本节将以前以 CarDealer 为发布者、Consumer 为监听器的示例修改为使用弱事件模式。

> 注意 对于动态创建的订阅者，为了避免资源泄露的风险，您需要特别关注事件。也就是说，您需要确保在订阅者超出作用域（不再需要）之前取消事件订阅，或者使用弱事件。

## 弱事件管理器

要使用弱事件，需要创建一个从 WeakEventManager 派生的类，该类定义在程序集 WindowsBase 的命名空间 System.Windows 中。

类 WeakCarInfoEventManager 是弱事件管理器类，用于管理 NewCarInfo 事件中发布者和监听器之间的连接。该类实现了单例模式，因此只创建一个实例。静态属性 CurrentManager 在不存在该类型对象时创建 WeakCarInfoEventManager 类型的对象，并返回对其的引用。使用 WeakCarInfoEventManager.CurrentManager 可以从 WeakCarInfoEventManager 访问单例对象。

使用弱事件模式时，弱事件管理器类需要静态方法 AddListener 和 RemoveListener。监听器通过这些方法连接和断开发布者的事件，而不是直接使用发布者的事件。监听器还需要实现接口 IWeakEventListener，该接口将在后面展示。使用 AddListener 和 RemoveListener 方法时，会调用基类 WeakEventManager 的方法来添加和删除监听器。

使用 WeakCarInfoEventManager 类时，还需要重写基类的 StartListening 和 StopListening 方法。当添加第一个监听器时调用 StartListening，当删除最后一个监听器时调用 StopListening。StartListening 和 StopListening 分别订阅和取消订阅弱事件管理器的一个方法，以监听来自发布者的事件。如果弱事件管理器类需要连接到不同的发布者类型，可以在进行强制转换之前检查源对象的类型信息。然后通过调用基类的 DeliverEvent 方法将事件转发给监听器，该方法反过来会在监听器中调用 IWeakEventListener 接口的 ReceiveWeakEvent 方法（代码文件 WeakEventsSample/WeakCarInfoEventManager.cs）：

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

      public static void RemoveListener(object source, IWeakEventListener listener)
      {
         CurrentManager.ProtectedRemoveListener(source, listener);
      }

      public static WeakCarInfoEventManager CurrentManager
      {
          get
          {
              var manager = GetCurrentManager(typeof(WeakCarInfoEventManager))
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

注意 WPF 利用弱事件模式使用了以下事件管理器类：CollectionChangedEventManager、CurrentChangedEventManager、CurrentChangingEventManager、PropertyChangedEventManager、DataChangedEventManager 和 LostFocusEventManager。

对于发布者类 CarDealer，无需进行任何更改。它的实现与之前相同。

## 事件监听器

需要修改监听器以实现接口 IWeakEventListener。该接口定义了方法 ReceiveWeakEvent，当事件到达时由弱事件管理器调用。该方法实现充当代理，进而调用方法 NewCarIsHere（代码文件 WeakEventsSample/Consumer.cs）：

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

        public void NewCarIsHere(object sender, CarInfoEventArgs e)
        {
            Console.WriteLine("{0}: car {1} is new", name, e.Car);
        }

        bool IWeakEventListener.ReceiveWeakEvent(Type managerType, object sender,
            EventArgs e)
        {
            NewCarIsHere(sender, e as CarInfoEventArgs);
            return true;
        }
    }
}
```

在 Main 方法中，发布者和监听器的连接现在是通过使用 WeakCarInfoEventManager 类的静态方法 AddListener 和 RemoveListener 来建立的（代码文件 WeakEventsSample/Program.cs）：

```
static void Main()
{
    var dealer = new CarDealer();

    var michael = new Consumer("Michael");
    WeakCarInfoEventManager.AddListener(dealer, michael);

    dealer.NewCar("Mercedes");

    var sebastian = new Consumer("Sebastian");
    WeakCarInfoEventManager.AddListener(dealer, sebastian);

    dealer.NewCar("Ferrari");

    WeakCarInfoEventManager.RemoveListener(dealer, michael);

    dealer.NewCar("Red Bull Racing");
}
```

通过实现弱事件模式的这项额外工作，发布者和监听器不再是强连接的。当监听器不再被引用时，它可以被垃圾回收。

## 泛型弱事件管理器

.NET 4.5 提供了一种新的弱事件管理器实现。泛型类 WeakEventManager<TEventSource, TEventArgs> 派生自基类 WeakEventManager，使处理弱事件变得容易得多。使用此类，不再需要为每个事件实现自定义弱事件管理器类，也不再要求消费者实现接口 IWeakEventsListener。所需要的只是在订阅事件时使用泛型弱事件管理器。

用于订阅事件的主程序现已更改为使用泛型 WeakEventManager，事件源为 CarDealer 类型，随事件传递的事件参数为 CarInfoEventArgs 类型。该类定义了用于订阅事件的 AddHandler 方法和用于取消订阅的 RemoveHandler 方法。然后程序与之前一样工作，但代码量大大减少：

```
var dealer = new CarDealer();

var michael = new Consumer("Michael");
```

