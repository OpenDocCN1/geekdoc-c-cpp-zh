

catch (MessageQueueException ex)
{
    Console.WriteLine(ex.Message);
}
}

图 47-7 显示了计算机管理管理工具，您可以在其中查看到达队列的消息。

![](img/9fdff676649c44eb6299d9627f96c2c3_1510_0.png)

### 图 47-7

通过打开消息并选择对话框中的 Body 选项卡（参见图 47-8），您可以看到消息是使用 XML 格式化的。确定消息的格式化方式是与消息队列关联的格式化程序的功能。

## 消息格式化程序

消息传输到队列的格式取决于格式化程序。MessageQueue 类具有一个 Formatter 属性，可通过该属性分配格式化程序。默认格式化程序 XmlMessageFormatter 以 XML 语法格式化消息，如前面的示例所示。

消息格式化程序实现了接口 IMessageFormatter。命名空间 System.Messaging 中提供了三种消息格式化程序：

- XmlMessageFormatter 是默认格式化程序。它使用 XML 序列化对象。有关 XML 格式化的更多信息，请参见第 34 章，“操作 XML”。
- 使用 BinaryMessageFormatter 时，消息以二进制格式序列化。这些消息比使用 XML 格式化的消息更短。
- ActiveXMessageFormatter 是一种二进制格式化程序，以便可以使用 COM 对象读取或写入消息。使用此格式化程序，您可以使用 .NET 类将消息写入队列，并使用 COM 对象从队列读取消息，或者反之亦然。

![](img/9fdff676649c44eb6299d9627f96c2c3_1510_1.png)

### 图 47-8

图 47-8 中显示的带 XML 的示例消息在图 47-9 中使用 BinaryMessageFormatter 格式化。

## 发送复杂消息

与传递字符串不同，您可以将对象传递给 MessageQueue 类的 Send 方法。类的类型必须满足某些特定要求，但这些要求取决于格式化程序。

对于二进制格式化程序，类必须使用 [Serializable] 特性进行序列化。使用 .NET 运行时序列化时，所有字段都会被序列化。（这包括私有字段。）可以通过实现接口 ISerializable 来定义自定义序列化。有关 .NET 运行时序列化的更多信息，请参见第 24 章，“操作文件和注册表。”

XML 序列化使用 XML 格式化程序进行。使用 XML 序列化时，所有公共字段和属性都会被序列化。可以通过使用 System.Xml.Serialization 命名空间中的特性来影响 XML 序列化。有关 XML 序列化的更多信息，请参见第 34 章。

![](img/9fdff676649c44eb6299d9627f96c2c3_1511_0.png)

## 接收消息

要读取消息，同样可以使用 MessageQueue 类。使用 Receive 方法，会读取并从队列中移除一条消息。如果以不同优先级发送消息，则会读取优先级最高的消息。读取同一优先级的消息可能意味着先发送的消息不一定是先读取的消息，因为网络上的消息顺序无法保证。为了保证顺序，应使用事务性消息队列。

在以下示例中，从私有队列 MyPrivateQueue 读取一条消息。之前，向消息传递了一个简单的字符串。使用 XmlMessageFormatter 读取消息时，必须将发送的对象类型传递给格式化程序的构造函数。在示例中，类型 System.String 被传递给 XmlMessageFormatter 构造函数的参数数组。此构造函数允许传递包含类型字符串的字符串数组或 Type 数组。

使用 Receive 方法读取消息，然后将消息正文写入控制台（代码文件 WorkingWithQueues/SendReceive/Program.cs）：

```csharp
using System;
using System.Messaging;

namespace Wrox.ProCSharp.Messaging
{
   class Program
   {
      static void Main()
      {
         var queue = new MessageQueue(@".\Private$\MyPrivateQueue");
         queue.Formatter = new XmlMessageFormatter(
            new string[] { "System.String" });

         Message message = queue.Receive();
         Console.WriteLine(message.Body);
      }
   }
}
```

Receive 方法以同步方式行为，如果队列中没有消息，则会等待直到有消息进入队列。

## 枚举消息

与使用 Receive 方法逐条读取消息不同，您可以使用枚举器遍历所有消息。MessageQueue 类实现了接口 IEnumerable，因此可以与 foreach 语句一起使用。在这里，消息不会从队列中移除，但您可以查看消息以获取其内容：

```csharp
var queue = new MessageQueue(@".\Private$\MyPrivateQueue*");
queue.Formatter = new XmlMessageFormatter(
new string[] {"System.String"});
foreach (Message message in queue)
{
Console.WriteLine(message.Body);
}
```

与使用 IEnumerable 接口不同，您可以使用类 MessageEnumerator。MessageEnumerator 实现了接口 IEnumerator，但具有更多功能。使用 IEnumerator 接口时，消息不会从队列中移除。MessageEnumerator 的 RemoveCurrent 方法从枚举器的当前光标位置移除消息。

在示例中，MessageQueue 方法 GetMessageEnumerator 访问 MessageEnumerator。MoveNext 方法使用 MessageEnumerator 逐条查看消息。MoveNext 方法被重载以允许将时间跨度作为参数。这是使用此枚举器的一大优势。在这里，线程可以等待直到消息到达队列，但仅限于指定的时间跨度。由 IEnumerator 接口定义的 Current 属性返回对消息的引用：

```csharp
var queue = new MessageQueue(@".\Private$\MyPrivateQueue*");
queue.Formatter = new XmlMessageFormatter(
new string[] {"System.String"});
using (MessageEnumerator messages = queue.GetMessageEnumerator())
{
while (messages.MoveNext(TimeSpan.FromMinutes(30)))
{
Message message = messages.Current;
Console.WriteLine(message.Body);
}
}
```

## 异步读取

MessageQueue 类的 Receive 方法会等待直到可以从队列读取消息。为了避免阻塞线程，可以在 Receive 方法的重载版本中指定超时。要在超时后从队列读取消息，必须再次调用 Receive。与轮询消息不同，可以调用异步方法 BeginReceive。在使用 BeginReceive 启动异步读取之前，应设置事件 ReceiveCompleted。ReceiveCompleted 事件需要一个 ReceiveCompletedEventHandler 委托，该委托引用当消息到达队列并可读取时调用的方法。在示例中，方法 MessageArrived 传递给 ReceiveCompletedEventHandler 委托（代码文件 WorkingWithQueues/ReceiveMessageAsync/Program.cs）：

```csharp
var queue = new MessageQueue(@".\Private$\MyPrivateQueue*");
queue.Formatter = new XmlMessageFormatter(
new string[] {"System.String"});
queue.ReceiveCompleted += MessageArrived;
queue.BeginReceive();
// thread does not wait
```

处理程序方法 MessageArrived 需要两个参数。第一个参数是事件的源，即 MessageQueue。第二个参数是 ReceiveCompletedEventArgs 类型，包含消息和异步结果。在示例中，调用队列的 EndReceive 方法以获取异步方法的结果，即消息：

```csharp
public static void MessageArrived(object source, ReceiveCompletedEventArgs e)
{
    MessageQueue queue = (MessageQueue)e.Source;
    Message message = queue.EndReceive(e.AsyncResult);
    Console.WriteLine(message.Body);
}
```

如果不应从队列中移除消息，可以将 BeginPeek 和 EndPeek 方法与异步 I/O 一起使用。

## 课程订单应用程序

为了演示消息队列的使用，在本节中，您将创建一个用于订购课程的示例解决方案。该示例解决方案由三个程序集组成：

- 一个组件库 (CourseOrder)，包含队列中发送和接收的消息的实体类
- 一个 WPF 应用程序 (CourseOrderSender)，向消息队列发送消息
- 一个 WPF 应用程序 (CourseOrderReceiver)，从消息队列接收消息

## 课程订单类库

发送和接收应用程序都需要订单信息。出于此原因，实体类被放入一个单独的程序集。CourseOrder 程序集包括三个实体类：CourseOrder、Course 和 Customer，以及一个基类 BindableBase。在示例应用程序中，并非所有属性都像在实际应用程序中那样实现，但实现了足够展示概念的属性。

在文件 BindableBase.cs 中定义了类 BindableBase。该类实现了接口 INotifyPropertyChanged，并提供了方法 SetProperty，该方法可以从派生类的属性设置器中调用（代码文件 CourseOrderApplication/CourseOrder/BindableBase.cs）。

```csharp
using System.Collections.Generic;
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace Wrox.ProCSharp.Messaging
{
    public abstract class BindableBase : INotifyPropertyChanged
    {
        protected void SetProperty<T>(ref T prop, T value,
            [CallerMemberName] string callerName = "")
        {
            if (!EqualityComparer<T>.Default.Equals(prop, value))
            {
                prop = value;
                OnPropertyChanged(callerName);
            }
        }
    }
}
```

