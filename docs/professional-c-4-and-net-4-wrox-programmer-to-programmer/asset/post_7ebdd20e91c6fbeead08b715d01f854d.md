
The file Customer.cs includes the class Customer, which includes properties for the company and contact names:

```
namespace Wrox.ProCSharp.Messaging
{
    public class Customer
    {
        public string Company { get; set; }
        public string Contact { get; set; }
    }
}
```

The class CourseOrder in the file CourseOrder.cs maps a customer and a course inside an order and defines whether the order is high priority. This class also defines the name of the queue that is set to a format name of a public queue. The format name is used to send the message, even if the queue cannot be reached currently. You can get the format name by using the Computer Management snap-in to read the ID of the message queue. If you don't have access to an Active Directory to create a public queue, you can easily change the code to use a private queue.

```
namespace Wrox.ProCSharp.Messaging
{
    public class CourseOrder
    {
        public const string CourseOrderQueueName =
            "*FormatName:Public:3099CE53-4282-4697-93E2-E955B815EB13*";
        public Customer Customer { get; set; }
        public Course Course { get; set; }
    }
}
```

## Course Order Message Sender

The second part of the solution is a Windows application called CourseOrderSender. With this application, course orders are sent to the message queue. The assemblies System.Messaging and CourseOrder must be referenced.

The user interface of this application is shown in Figure 46-10. The items of the combo box comboCourses include several courses such as Advanced .NET Programming, Programming with LINQ, and Distributed Application Development using WCF.

When the Submit Order button is clicked, the handler method buttonSubmit_Click() is invoked. With this method, a CourseOrder object is created and filled with the content from the TextBox and ComboBox controls. Then a MessageQueue instance is created to open a public queue with a format name. With the Send() method, the CourseOrder object is passed to serialize it with the default XmlMessageFormatter and to write it to the queue:

![](img/70ec1e507fa16a933b9a183760a019c9_1432_0.png)

```
private void buttonSubmit_Click(object sender, RoutedEventArgs e)
{
    try
    {
        var order = new CourseOrder();
        order.Course = new Course()
        {
            Title = comboBoxCourses.SelectedItem.ToString()
        };
        order.Customer = new Customer()
        {
            Company = textCompany.Text,
            Contact = textContact.Text
        };
        using (var queue = new MessageQueue(CourseOrder.CourseOrderQueueName))
        {
            queue.Send(order, String.Format("Course Order ({0})",
            order.Customer.Company));
        }
        MessageBox.Show("Course Order submitted", "Course Order",
            MessageBoxButton.OK, MessageBoxImage.Information);
    }
    catch (MessageQueueException ex)
    {
        MessageBox.Show(ex.Message, "Course Order Error",
            MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

code snippet CourseOrderSender/CourseOrderWindow.xaml.cs

## Sending Priority and Recoverable Messages

Messages can be prioritized by setting the Priority property of the Message class. If messages are specially configured, a Message object must be created where the body of the message is passed in the constructor.

In the example, the priority is set to MessagePriority.High if the checkBoxPriority check box is checked. MessagePriority is an enumeration that allows you to set values from Lowest (0) to Highest (7). The default value, Normal, has a priority value of 3.

To make the message recoverable, the property Recoverable is set to true:

```
private void buttonSubmit_Click(object sender, RoutedEventArgs e)
{
    try
    {
        var order = new CourseOrder
        {
            Course = new Course
            {
                Title = comboBoxCourses.Text
            },
            Customer = new Customer
            {
                Company = textCompany.Text,
                Contact = textContact.Text
            }
        };
        using (var queue = new MessageQueue(CourseOrder.CourseOrderQueueName))
        using (var message = new Message(order))
        {
            if (checkBoxPriority.IsChecked == true)
            {
                message.Priority = MessagePriority.High;
            }
            message.Recoverable = true;
            queue.Send(message, String.Format("Course Order {0}",
            order.Customer.Company));
        }
        MessageBox.Show("Course Order submitted");
    }
    catch (MessageQueueException ex)
    {
        MessageBox.Show(ex.Message, "Course Order Error",
        MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

code snippet CourseOrderSender/CourseOrderWindow.xaml.cs

By running the application, you can add course orders to the message queue (see Figure 46-11).

![](img/70ec1e507fa16a933b9a183760a019c9_1434_0.png)

FIGURE 46-11

![](img/70ec1e507fa16a933b9a183760a019c9_1434_1.png)

FIGURE 46-12

## Course Order Message Receiver

The design view of the Course Order receiving application that reads messages from the queue is shown in Figure 46-12. This application displays labels of every control in the listOrders list box. When an order is selected, the content of the order is displayed with the controls on the right side of the application.

In the constructor of the Window class CourseOrderReceiverWindow, the MessageQueue object is created that references the same queue that was used with the sending application. For reading messages, the XmlMessageFormatter with the types that are read is associated with the queue using the Formatter property.

To display the available messages in the list, a new task is created that peeks at messages in the background. The task's main method is PeekMessages.

> You can read more about tasks in Chapter 20.

```
using System;
using System.Messaging;
using System.Threading;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Threading;

namespace Wrox.ProCSharp.Messaging
{
    public partial class CourseOrderReceiverWindow : Window
    {
        private MessageQueue orderQueue;

        public CourseOrderReceiverWindow()
        {
            InitializeComponent();

            string queueName = CourseOrder.CourseOrderQueueName;
            orderQueue = new MessageQueue(queueName);
            orderQueue.Formatter = new XmlMessageFormatter(
                new Type[]
                {
                    typeof(CourseOrder),
                    typeof(Customer),
                    typeof(Course)
                });
        }

        // start the task that fills the ListBox with orders
        Task t1 = new Task(PeekMessages);
        t1.Start();
    }
}
```

code snippet CourseOrderReceiver/CourseOrderReceiverWindow.xaml.cs

The task's main method, PeekMessages(), uses the enumerator of the message queue to display all messages. Within the while loop, the messagesEnumerator checks to see if there is a new message in the queue. If there is no message in the queue, the thread waits three hours for the next message to arrive before it exits.

To display every message from the queue in the list box, the thread cannot directly write the text to the list box, but needs to forward the call to the list box's creator thread. Because WPF controls are bound to a single thread, only the creator thread is allowed to access methods and properties. The Dispatcher.Invoke() method forwards the request to the creator thread:

```
private void PeekMessages()
{
    using (MessageEnumerator messagesEnumerator =
        orderQueue.GetMessageEnumerator2())
    {
        while (messagesEnumerator.MoveNext(TimeSpan.FromHours(3)))
        {
            var labelId = new LabelIdMapping()
            {
                Id = messagesEnumerator.Current.Id,
                Label = messagesEnumerator.Current.Label
            };
            Dispatcher.Invoke(DispatcherPriority.Normal,
                new Action<LabelIdMapping>(AddListItem),
                labelId);
        }
    }
    MessageBox.Show("No orders in the last 3 hours. Exiting thread",
        "Course Order Receiver", MessageBoxButton.OK,
        MessageBoxImage.Information);
}
```
