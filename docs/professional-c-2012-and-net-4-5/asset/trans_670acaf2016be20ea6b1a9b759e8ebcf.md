

```xml
<TextBlock Grid.Row="3" Grid.Column="1" Text="PRIORITY ORDER"
Visibility="{Binding Path=HighPriority}"/>
<Button Content="Click to Process Order" Content="Process Order"
IsEnabled="{Binding Path=CanProcessOrder}"
Click="ButtonProcessOrder_Click"/>
```

下一个代码片段中显示了类 CourseOrderInfo 的代码。该类派生自前面显示的基类 BindableBase，用于实现接口 INotifyPropertyChanged，并定义了从 XAML 进行数据绑定所需的所有属性（代码文件 CourseOrderApplication/CourseOrderReceiver/CourseOrderInfo.cs）：

```csharp
using System.Windows;
namespace Wrox.ProCSharp.Messaging
{
public class CourseOrderInfo : BindableBase
{
public CourseOrderInfo()
{
Clear();
}
private MessageInfo messageInfo;
public MessageInfo MessageInfo
{
get { return messageInfo; }
set
{
SetProperty(ref messageInfo, value);
}
}
private string course;
public string Course
{
get { return course; }
set
{
SetProperty(ref course, value);
}
}
private string company;
public string Company
{
get { return company; }
set
{
SetProperty(ref company, value);
}
}
private string contact;
public string Contact
{
get { return contact; }
set
{
SetProperty(ref contact, value);
}
}
private bool enableProcessing;
public bool EnableProcessing
{
    get
    {
        return enableProcessing;
    }
    set
    {
        SetProperty(ref enableProcessing, value);
    }
}
private Visibility highPriority;
public Visibility HighPriority
{
    get
    {
        return highPriority;
    }
    set
    {
        SetProperty(ref highPriority, value);
    }
}
public void Clear()
{
    Course = string.Empty;
    Company = string.Empty;
    EnableProcessing = false;
    HighPriority = Visibility.Hidden;
}
}
```

在窗口类 CourseOrderReceiverWindow 的构造函数中，创建了引用与发送应用程序使用的同一队列的 MessageQueue 对象。对于读取消息，使用 Formatter 属性将带有要读取类型的 XmlMessageFormatter 与队列关联。

要在列表中显示可用消息，将创建一个在后台窥视消息的新任务。该任务的主方法是 PeekMessages（代码文件 CourseOrderApplication/CourseOrderReceiver/CourseOrderReceiverWindow.xaml.cs）：

```csharp
using System;
using System.Collections.ObjectModel;
using System.Messaging;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Threading;

namespace Wrox.ProCSharp.Messaging
{
    public partial class CourseOrderReceiverWindow : Window
    {
        private MessageQueue ordersQueue;
        private ObservableCollection<MessageInfo> ordersList =
            new ObservableCollection<MessageInfo>();
        private object syncOrdersList = new object();

        public ObservableCollection<MessageInfo> OrdersList
        {
            get
            {
                return ordersList;
            }
        }

        protected override void OnClosed(EventArgs e)
        {
            base.OnClosed(e);
            if (ordersQueue != null)
                ordersQueue.Dispose();
        }

        public CourseOrderReceiverWindow()
        {
            InitializeComponent();
            this.DataContext = this;
            BindingOperations.EnableCollectionSynchronization(ordersList,
                syncOrdersList);

            ordersQueue = new MessageQueue(CourseOrder.CourseOrderQueueName);

            ordersQueue.Formatter = new XmlMessageFormatter(
                new Type[]
                {
                    typeof(CourseOrder),
                    typeof(Customer),
                    typeof(Course)
                });

            // start the task that fills the ListBox with orders
            Task.Factory.StartNew(PeekMessages);
        }
    }
}
```

> > 注意 可在第 21 章“任务、线程和同步”中阅读有关任务的更多内容。

任务的主方法 PeekMessages 使用消息队列的枚举器来显示所有消息。在 while 循环中，messagesEnumerator 检查队列中是否有新消息。如果队列中没有消息，任务将等待 3 小时以等待下一条消息到达，然后退出。

```csharp
private void PeekMessages()
{
    try
    {
        using (MessageEnumerator messagesEnumerator =
            ordersQueue.GetMessageEnumerator2())
        {
            while (messagesEnumerator.MoveNext(TimeSpan.FromHours(3)))
            {
                var messageInfo = new MessageInfo(
                {
                    Id = messagesEnumerator.Current.Id,
                    Label = messagesEnumerator.Current.Label
                });
                ordersList.Add(messageInfo);
            }
        }
        MessageBox.Show("No orders in the last 3 hours. Exiting thread",
            "Course Order Receiver", MessageBoxButton.OK,
            MessageBoxImage.Information);
    }
    catch (MessageQueueException ex)
    {
        MessageBox.Show(ex.Message, "Error", MessageBoxButton.OK,
        MessageBoxImage.Error);
    }
}
```

ListBox 控件包含 MessageInfo 类的元素。该类用于在列表框中显示消息的标签，但保持消息 ID 隐藏。消息 ID 可用于稍后读取消息（代码文件 CourseOrderApplication/CourseOrderReceiver/MessageInfo.cs）：

```csharp
private class MessageInfo
{
    public string Label { get; set; }
    public string Id { get; set; }

    public override string ToString()
    {
        return Label;
    }
}
```

ListBox 控件将 SelectedIndexChanged 事件与方法 listOrders_SelectionChanged 关联。该方法从当前选择中获取 LabelIdMapping 对象，并使用 ID 再次通过 PeekById 方法窥视消息。然后消息内容在 TextBox 控件中显示。由于默认情况下不读取消息优先级，必须设置属性 MessageReadPropertyFilter 以接收优先级（代码文件 CourseOrderApplication/CourseOrderReceiver/CourseOrderReceiverWindow.xaml.cs）：

```csharp
private void listOrders_SelectionChanged(object sender,
    SelectionChangedEventArgs e)
{
    var messageInfo = (sender as ListBox).SelectedItem as MessageInfo;
    if (messageInfo == null)
        return;

    ordersQueue.MessageReadPropertyFilter.Priority = true;
    Message message = ordersQueue.PeekById(messageInfo.Id);

    var order = message.Body as CourseOrder;
    if (order != null)
    {
        selectedCourseInfo.MessageInfo = messageInfo;
        selectedCourseInfo.Course = order.Course.Title;
        selectedCourseInfo.Company = order.Customer.Company;
        selectedCourseInfo.Contact = order.Customer.Contact;
        selectedCourseInfo.EnableProcessing = true;
    }
    if (message.Priority > MessagePriority.Normal)
    {
        selectedCourseInfo.HighPriority = Visibility.Visible;
    }
    else
    {
        selectedCourseInfo.HighPriority = Visibility.Hidden;
    }
    else
    {
        MessageBox.Show("The selected item is not a course order",
            "Course Order Receiver", MessageBoxButton.OK,
            MessageBoxImage.Warning);
    }
}
```

单击“处理订单”按钮时，将调用处理程序方法 `OnProcessOrder`。同样，这里引用了列表框中当前选定的消息，并通过调用方法 `ReceiveById` 从队列中删除该消息。

```csharp
private void buttonProcessOrder_Click(object sender, RoutedEventArgs e)
{
    Message message = ordersQueue.ReceiveById(
        SelectedCourseInfo.MessageInfo.Id);
    ordersList.Remove(SelectedCourseInfo.MessageInfo);
    listOrders.SelectedIndex = -1;
    selectedCourseInfo.Clear();
    MessageBox.Show("course order processed", "Course Order Receiver",
        MessageBoxButton.OK, MessageBoxImage.Information);
}
```

图 47-13 显示了正在运行的接收应用程序，该应用程序列出了队列中的四个订单，并且当前选中了一个订单。

## 接收结果

使用示例应用程序的当前版本时，发送应用程序永远不知道消息是否已被处理。要从接收器获取结果，可以使用确认队列或响应队列。

![](img/9fdff676649c44eb6299d9627f96c2c3_1523_0.png)

图 47-13

## 确认队列

使用确认队列，发送应用程序可以获取有关消息状态的信息。通过确认，您可以定义是否希望收到答复、一切是否正常，或是否出了问题。例如，当消息到达目标队列或消息被读取时，或者消息未到达目标队列或在超时前未被读取时，可以发送确认。

在示例中，Message 类的 AdministrationQueue 设置为 CourseOrderAck 队列，该队列必须像普通队列一样创建。此类型只是反向使用：原始发送者接收确认。将 AcknowledgeType 属性设置为 AcknowledgeTypes.FullReceive，以便在读取消息时获取确认：

