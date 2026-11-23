
With the Component Services Explorer, you can also view and configure the component itself. When opening child elements of the application, you can view the component Wrox.ProcSharp.EnterpriseServices.SimpleComponent. Selecting Action Properties opens the dialog shown in Figure 51-6. Using this dialog, you can configure these options:

- **Transactions** — On the Transactions tab, you can specify whether the component requires transactions. You use this feature in the next example.
- **Security** — If security is enabled for the application, you can define what roles are allowed to use the component with this configuration.
- **Activation** — The Activation configuration enables you to set object pooling and to assign a construction string.
- **Concurrency** — If the component is not thread-safe, concurrency can be set to Required or Requires New. This way the COM+ runtime allows only one thread at a time to access the component.

![](img/70ec1e507fa16a933b9a183760a019c9_1643_0.png)

FIGURE 51-6

## CLIENT APPLICATION

After building the serviced component library, you can create a client application. This can be as simple as a C# console application. After you’ve created the project for the client, you have to reference both the assembly from the serviced component, SimpleServer, and the assembly System.EnterpriseServices. Then you can write the code to instantiate a new SimpleComponent instance and invoke the method Welcome(). In the following code, the Welcome() method is called 10 times. The using statement helps release the resources allocated with the instance before the garbage collector takes action. With the using statement, the Dispose() method of the serviced component is called when the scope of the using statement ends:

```
using System;
namespace Wrox.ProcSharp.EnterpriseServices
{
    class Program
    {
        static void Main()
        {
            using (SimpleComponent obj = new SimpleComponent())
            {
                for (int i = 0; i < 10; i++)
                {
                    Console.WriteLine(obj.Welcome("Stephanie"));
                }
            }
        }
    }
}
```

code snippet ClientApplication/Program.cs

If you start the client application before configuring the server, the server will be configured automatically. The automatic configuration of the server is done with the values that you’ve specified using attributes. For a test you can unregister the serviced component and start the client again. If the serviced component is configured during the start of the client application, the startup needs more time. Remember that this feature is useful only during development time. Administrative rights are also needed for automatic deployment. If you are starting the application from within Visual Studio, you should start Visual Studio with administrative rights.

While the application is running, you can monitor the serviced component with the Component Services Explorer. By selecting Components in the tree view and choosing View > Detail, you can view the number of instantiated objects if the attribute [EventTrackingEnabled] is set.

As you've seen, creating serviced components is just a matter of deriving the class from the base class ServicedComponent, and setting some attributes to configure the application. Next, you see how transactions can be used with serviced components.

## TRANSACTIONS

Automatic transactions are the most frequently used feature of Enterprise Services. Using Enterprise Services, you can mark the components as requiring a transaction, and the transaction is then created from the COM+ runtime. All transaction-aware objects inside the component, such as ADO.NET connections, run inside the transaction.

> You can read more about the concepts of transactions in Chapter 23, "System.Transactions."

## Transaction Attributes

Serviced components can be marked with the [Transaction] attribute to define if and how transactions are required for the component.

Figure 51-7 shows multiple components with different transactional configurations. The client invokes component A. Because component A is configured with Transaction Required and no transaction existed previously, the new transaction, 1, is created. Component A invokes component B, which in turn invokes component C. Because component B is configured with Transaction Supported, and the configuration of component C is set to Transaction Required, all three components (A, B, and C) use the same transaction context. If component B were configured with the transaction setting NotSupported, component C would get a new transaction. Component D is configured with the setting New Transaction Required, so a new transaction is created when it is called by component A.

![](img/70ec1e507fa16a933b9a183760a019c9_1644_0.png)

The following table lists the different values that you can set with the TransactionOption enumeration:

| TRANSACTIONOPTION VALUE | DESCRIPTION |
| :--- | :--- |
| Required | Setting the [Transaction] attribute to TransactionOption.Required means that the component runs inside a transaction. If a transaction has been created already, the component will run in the same transaction. If no transaction exists, a transaction is created. |
| RequiresNew | TransactionOption.RequiresNew always results in a newly created transaction. The component never participates in the same transaction as the caller. |
| Supported | With TransactionOption.Supported, the component doesn't need transactions itself. However, the transaction spans the caller and the called component, if these components require transactions. |
| NotSupported | The option TransactionOption.NotSupported means that the component never runs in a transaction, regardless of whether the caller has a transaction. |
| Disabled | TransactionOption.Disabled means that a possible transaction of the current context is ignored. |

## Transaction Results

A transaction can be influenced by setting the consistent and the done bit of the context. If the consistent bit is set to true, the component is happy with the outcome of the transaction. The transaction can be committed if all components participating with the transaction are similarly successful. If the consistent bit is set to false, the component is not happy with the outcome of the transaction, and the transaction is aborted when the root object that started the transaction is finished. If the done bit is set, the object can be deactivated after the method call ends. A new instance is created with the next method call.

The consistent and done bits can be set using four methods of the ContextUtil class with the results that you can see in the following table.

| CONTEXTUTIL METHOD | CONSISTENT BIT | DONE BIT |
| :--- | :--- | :--- |
| SetComplete | True | true |
| SetAbort | False | true |
| EnableCommit | True | false |
| DisableCommit | False | false |

With .NET it is also possible to set the consistent and done bit by applying the attribute [AutoComplete] to the method instead of calling the ContextUtil methods. With this attribute the method ContextUtil.SetComplete() is called automatically if the method is successful. If the method fails and an exception is thrown, with [AutoComplete] the method ContextUtil.SetAbort() is called.

## SAMPLE APPLICATION

This sample application simulates a simplified scenario that writes new orders to the Northwind sample database. As shown in Figure 51-8, multiple components are used with the COM+ application. The class OrderControl is called from the client application to create new orders. OrderControl uses the OrderData component. OrderData has the responsibility of creating a new entry in the Order table of the Northwind database. The OrderData component uses the OrderLineData component to write Order Detail entries to the database. Both OrderData and OrderLineData must participate in the same transaction.

![](img/70ec1e507fa16a933b9a183760a019c9_1646_0.png)

Start by creating a C# Component library with the name NorthwindComponents. Sign the assembly with a keyfile, and define the Enterprise Services application attributes as shown in the following code:

```
[assembly: ApplicationName("*Wrox.NorthwindDemo*")]
[assembly: ApplicationActivation(ActivationOption.Server)]
[assembly: ApplicationAccessControl(false)]
```

## Entity Classes

Next add the entity classes Order and OrderLine that represent the columns in the Northwind database tables Order and Order Details. Entity classes are data holders representing the data that is important for the application domain — in that case for doing orders. The class Order has a static method Create() that creates and returns a new instance of the class Order, and initializes this instance with the arguments passed to this method. Also, the class Order has some read-only properties OrderId, CustomerID, OrderDate, ShipAddress, ShipCity, and ShipCountry. The value of the OrderId property is not known at creation time of the class Order, but because the Order table in the Northwind database has an auto-increment attribute, the value is known after the order is written to the database. The method SetOrderId() is used to set the corresponding ID after the order has been written to the database. Because this method is called by a class inside the same assembly, the access level of this method is set to internal. The method AddOrderLine() adds order details to the order:

```
using System;
using System.Collections.Generic;

namespace Wrox.ProCSharp.EnterpriseServices
{
    [Serializable]
    public class Order
    {
        public static Order Create(string customerid, DateTime orderDate,
            string shipaddress, string shipcity, string shipCountry)
        {
            return new Order
            {
                CustomerId = customerid,
                OrderDate = orderDate,
                ShipAddress = shipAddress,
                ShipCity = shipcity,
                ShipCountry = shipCountry
            };
        }

        public Order()
        {
        }
    }
}
```
