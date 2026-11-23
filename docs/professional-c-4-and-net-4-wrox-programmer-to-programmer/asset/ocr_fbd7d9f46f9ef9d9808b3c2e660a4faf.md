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

# Course Order Message Sender

The second part of the solution is a Windows application called CourseOrderSender. With this application, course orders are sent to the message queue. The assemblies System.Messaging and CourseOrder must be referenced.

The user interface of this application is shown in Figure 46-10. The items of the combo box comboCourses include several courses such as Advanced .NET Programming, Programming with LINQ, and Distributed Application Development using WCF.

When the Submit Order button is clicked, the handler method buttonSubmit_Click() is invoked. With this method, a CourseOrder object is created and filled with the content from the TextBox and ComboBox controls. Then a MessageQueue instance is created to open a public queue with a format name. With the Send() method, the CourseOrder object is passed to serialize it with the default XmlMessageFormatter and to write it to the queue:

![](bbox=[0.67, 0.59, 0.93, 0.81])

```
private void buttonSubmit_Click(object sender, RoutedEventArgs e)
{
 try
 {
 var order = new CourseOrder();
```