```
<endpoint address="net.msmq://localhost/private/courseorder*"
	binding="netMsmqBinding"
	bindingConfiguration="NonTransactionalQueueBinding"
	name="OrderQueueEP"
	contract="Wrox.ProCSharp.Messaging.ICourseOrderService" />
</service>
</system.serviceModel>
</configuration>
```

The click event handler of the buttonProcessOrder button removes the selected course order from the collection class (code file CourseOrderApplicationWCF/CourseOrderReceiver/CourseOrderReceiverWindow.xaml.cs):

```
private void buttonProcessOrder_Click(object sender, RoutedEventArgs e)
{
	var orders = listOrders.SelectedItem as CourseOrder;
	courses.Remove(courseOrder);
	listOrders.SelectedIndex = -1;
	buttonProcessOrder.IsEnabled = false;
	MessageBox.Show("Course Order processed", "Course Order Receiver*",
		MessageBoxButton.OK, MessageBoxImage.Information);
}
```

# # WCF Message Sender Application

The sending application is modified to make use of a WCF proxy class. For the contract of the service, the assembly CourseOrderServiceContract is referenced, and the assembly System.ServiceModel is required for use of the WCF classes.

In the click event handler of the buttonSubmit control, the ChannelFactory class returns a proxy. The proxy sends a message to the queue by invoking the method AddCourseOrder (code file CourseOrderApplicationWCF/CourseOrderSender/CourseOrderWindow.xaml.cs):

```
private void buttonSubmit_Click(object sender, RoutedEventArgs e)
{
	try
	{
		var factory = new ChannelFactory<ICourseOrderService>("queueEndpoint");
		ICourseOrderService proxy = factory.CreateChannel();
		proxy.AddCourseOrder(CourseOrder);
		factory.Close();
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

The application configuration file defines the client part of the WCF connection. Again, the netMsmqBinding is used (config file CourseOrderApplicationWCF/CourseOrderSender/app.config):

```
<?xml version="1.0"?>
<configuration>
<startup>
```