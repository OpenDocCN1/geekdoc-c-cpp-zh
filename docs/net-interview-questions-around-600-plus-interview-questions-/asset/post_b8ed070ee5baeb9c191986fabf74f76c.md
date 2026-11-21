
In this section the [ServiceBehavior] attribute specifies the transaction isolation level property. Transaction isolation specifies the degree of isolation most compatible with other applications. So let's review what are the different levels you can provide in transaction isolation. The data affected by a transaction is called volatile.

**Chaos** : pending changes from more highly isolated transactions cannot be overridden.
**ReadCommitted** : Volatile data can be modified but it cannot be read during the transaction.
**ReadUncommitted** : Volatile data can be read as well as modified during the transaction.
**RepeatableRead** : Volatile data can be read but not modified during the transaction and also new data can be added.
**Serializable** : Volatile data can be only read. But no modifications and adding of new data is allowed.
**Snapshot** : Volatile data can be read. But before modifying the data it verifies if any other transaction had changed data. If yes then it raises error.

By default, the System.Transactions infrastructure creates Serializable transactions.

This defines the transaction behavior within the service. [OperationBehavior] has a property called TransactionScope. TransactionScope setting indicates that operation must be called within a transaction scope. You can also see TransactionAutoComplete is set to true which indicates that transaction will complete by default if there are no errors. If you do not provide the TransactionAutoComplete to true then you will need to call OperationContext.Current.SetTransactionComplete() to make the transaction complete.

Now let's make a walkthrough of the client side code for the service. and you can see from the client we need to define IsolationLevel and the scope while making the call to our UpdateAccounts method.

### (A) Can we do transactions using MSMQ?

While doing MSMQ there can be scenarios in the project where we would like either all the messages are uploaded to MSMQ or all messages read from MSMQ. After any message is read from MSMQ it's deleted from the queue. So some times this can be critical if there are exceptions in reading or uploading messages. As said before WCF transaction can be applied to database as well as other operations like MSMQ. So let's try to understand the same by doing a small sample.

Below is a numbered code snippet of MSMQ transactions.

- 1. SendMessage is the exposed method in the service. We have marked this method as TransactionScopeRequired=true
- 2. On the client side we have use the transactionscope to say that we are starting a transaction to MSMQ server. You can see we have used the sendMessage to send the messages to MSMQ.
- 3. We can then use Complete or Dispose method to complete or rollback the transactions.

> Note : You can get the below sample code in WCF\MSMQTransactions folder.

The below MSMQ transaction code ensures that either all messages are send to the server or none are sent. Thus satisfying consistency property of transactions.

![](img/2f7f6d57daf7bad0a388e880ce82d059_327_0.png)

Figure 15.28 : Transaction snippet code

### (A) Can we have two way communications in MSMQ?

Yes

### (A) What are Volatile queues?

There are scenarios in the project when you want the message to deliver in proper time. The timely delivery of message is more important than losing message. In these scenarios Volatile queues are used.

Below is the code snippet which shows how to configure Volatile queues. You can see the bindingConfiguration property set to VolatileBinding. This code will assure that message will deliver on time but there is a possibility that you can lose data.

```
<appSettings>
    <!-- use appSetting to configure MSMQ queue name -->
    <add key="queueName" value=".\private$\ServiceModelSamplesVolatile" />
</appSettings>
<system.serviceModel>
    <services>
        <service name="Samples.StockTickerServ"
            behaviorConfiguration="CalculatorServiceBehavior">
            ...
            <!-- Define NetMsmqEndpoint -->
            <endpoint address="net.msmq://localhost/private/
                ServiceModelSamplesVolatile"
                binding="netMsmqBinding"
                bindingConfiguration="volatileBinding"
                contract="Samples.InterfaceStockTicker" />
            ...
        </service>
    </services>
    <bindings>
        <netMsmqBinding>
            <binding name="volatileBinding"
                durable="false"
                exactlyOnce="false" />
        </netMsmqBinding>
    </bindings>
    ...
</system.serviceModel>
```

### (A) What are Dead letter queues?

The main use of queue is that you do not need the client and the server running at one time. So it's possible that a message will be in queue for long time until the server or client picks it up. But there are scenarios where a message is of no use after a certain time. So these kinds of messages if not delivered within that time span it should not be sent to the user.

Below is the config snippet which defines for how much time the message should be in queue.

```
<bindings>
<netMsmqBinding>
<binding name="MyBindings"
    deadLetterQueue="Custom"
    customDeadLetterQueue=".net.msmq://localhost/private/
    ServiceModelSamples"
    timeToLive="00:00:02"/>
</netMsmqBinding>
```

### (A) What is a poison message?

A poison message is a message which is read again and again but due to some reason the message is not processed. This activity can go on forever. NetMsmqBinding supports detection of such kind of message and can be handled in several ways depending on application.

## Windows Presentation Foundation (Vista Series)

### (B) What is WPF?

Windows Presentation Foundation (Avalon was the code name for WPF) is the new presentation API in WinFX. WPF is a two and three dimensional graphics engine. It has the following capabilities :

- Has all equivalent common user controls like buttons, check boxes sliders etc.
- Fixed and flow format documents
- Has all the capabilities of HTML and Flash
- 2D and 3D vector graphics
- Animation
- Multimedia
- Data binding

### (B) What is XAML?

XAML (pronounced as Zammel) is a declarative XML-based language by which you can define object and properties in XML. XAML document is loaded by a XAML parser. XAML parser instantiates objects and set their properties. XAML describes objects, properties and their relation in between them. Using XAML you can create any kind of objects that means graphical or non-graphical. WPF parses the XAML document and instantiates the objects and creates the relation as defined by XAML. So XAML is a XML document which defines objects and properties and WPF loads this document in actual memory.

### (I) What are dependency properties?

These are dependency properties that belong to one class but can be used in another.

Consider the below code snippet :

```
<Rectangle Height="72" Width="131" Canvas.Left="74" Canvas.Top="77" />
```

Height and Width are regular properties of the Rectangle. But Canvas.Top and Canvas.Left is dependency property as it belongs to the canvas class. It's used by the Rectangle to specify its position within Canvas.

### (A) Are XAML file compiled or built on runtime?

XAML files are usually compiled rather than parsing on runtime. But it also supports parsing during runtime. When we build a XAML based project you will see it creates .g.cs extension in obj\Debug folder. So for every XAML file you will find a .g.cs file. For instance a Shiv.XAML will have Shiv.g.cs file in obj\Debug folder. In short in runtime you actually do not see the XAML file. But if you want to do runtime parsing of XAML file it also allows that to be done.

### (B) Can you explain how we can separate code and XAML?

This is one of the most important features of WPF, separating the XAML from the code to be handled. So designers can independently work on the presentation of the application and developers can actually write the code logic independent of how the presentation is.

![](img/2f7f6d57daf7bad0a388e880ce82d059_331_0.png)

Figure 16.1 : XAML and behind code in action

Above is the code snippet which shows a XAML file and the code completely detached from the XAML presentation. In order to associate a class with XAML file you need to specify the x:Class attribute. Any event specified on the XAML object can be connected by defining a method with sender and event values. You can see from the above code snippet we have linked the MyClickEvent to an event in the behind code.

> Note : You can get a simple sample in WindowsSimpleXAML folder. Feel free to experiment with the code... experimenting will teach you much more than reading something theoretical.

### (B) How can we access XAML objects in behind code?

To access XAML objects in behind code you just need to define them with the same name as given in the XAML document. For instance in the below code snippet we named the object as objectx and the object is defined with the same name in the behind code.
