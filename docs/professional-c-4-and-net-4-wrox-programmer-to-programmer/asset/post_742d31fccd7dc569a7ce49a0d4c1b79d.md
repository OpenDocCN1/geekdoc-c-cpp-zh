
| SERVICE BEHAVIOR PROPERTY | DESCRIPTION |
| :--- | :--- |
| ConcurrencyMode | Because stateful objects can be used by multiple clients (or multiple threads of a single client), you must pay attention to concurrency issues with such object types. If the property ConcurrencyMode is set to Multiple, multiple threads can access the object, and you must deal with synchronization. If you set the option to Single, only one thread accesses the object at a time. Here, you don't have to do synchronization; however, scalability problems can occur with a higher number of clients. The value Reentrant means only a thread coming back from a callout might access the object. For stateless objects, this setting has no meaning, because new objects are instantiated for each call. Multiple clients can be shared. |
| UseSynchronizationContext | With Windows Forms and WPF, members of controls can be invoked only from the creator thread. If the service is hosted in a Windows application, and the service methods invoke control members, set the UseSynchronizationContext to true. This way, the service runs in a thread defined by the SynchronizationContext. |
| IncludeExceptionDetailInFaults | With .NET, errors show up as exceptions. SOAP defines that a SOAP fault is returned to the client in case a server has a problem. For security reasons, it's not a good idea to return details of server-side exceptions to the client. Thus, by default, exceptions are converted to unknown faults. To return exceptions to the client, you must set the property IncludeExceptionDetailInFaults for debugging purposes. It can be helpful to return the exception information. This is the case when changing the setting of IncludeExceptionDetailInFaults to true. Here a FaultException<Detail> is thrown where the original exception contains the detail information. |
| MaxItemsInObjectGraph | With the property MaxItemsInObjectGraph, you can limit the number of objects that are serialized. The default limitation might be too low if you serialize a tree of objects. |
| ValidateMustUnderstand | The property ValidateMustUnderstand set to true means that the SOAP headers must be understood (which is the default). |

To demonstrate a service behavior, the interface IStateService defines a service contract with two operations to set and get state. With a stateful service contract, a session is needed. That's why the SessionMode property of the service contract is set to SessionMode.Required. The service contract also defines methods to initiate and close the session by applying the IsInitiating and IsTerminating properties to the operation contract:

```csharp
[ServiceContract(SessionMode=SessionMode.Required)]
public interface IStateService
{
    [OperationContract(IsInitiating=true)]
    void Init(int i);

    [OperationContract]
    void SetState(int i);

    [OperationContract]
    int GetState();

    [OperationContract(IsTerminating=true)]
    void Close();
}
```

code snippet StateServiceSample/IStateService.cs

The service contract is implemented by the class StateService. The service implementation defines the InstanceContextMode.PerSession to keep state with the instance:

```csharp
[ServiceBehavior(InstanceContextMode=InstanceContextMode.PerSession)]
public class StateService : IStateService
{
    int i = 0;
    public void Init(int i)
    {
        this.i = i;
    }
    public void SetState(int i)
    {
        this.i = i;
    }
    public int GetState()
    {
        return i;
    }
    public void Close()
    {
    }
}
```

code snippet StateServiceSample/StateService.cs

Now the binding to the address and protocol must be defined. Here, the basicHttpBinding is assigned to the endpoint of the service:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <system.serviceModel>
    <services>
      <service behaviorConfiguration="StateServiceSample.ServiceBehavior*"
               name="Wrox.ProCSharp.WCF.StateService">
        <endpoint address="" binding="basicHttpBinding"
                  bindingConfiguration=""
                  contract="Wrox.ProCSharp.WCF.IStateService">
        </endpoint>
        <endpoint address="mex" binding="mexHttpBinding"
                  contract="IMetadataExchange" />
        <host>
          <baseAddresses>
            <add baseAddress="http://localhost:8731/Design_Time_Addresses/
                  StateServiceSample/Service1/" />
          </baseAddresses>
        </host>
      </service>
    </services>
    <behaviors>
      <serviceBehaviors>
        <behavior name="StateServiceSample.ServiceBehavior*">
          <serviceMetadata httpGetEnabled="True"/>
        </behavior>
      </serviceBehaviors>
    </behaviors>
  </system.serviceModel>
</configuration>
```

code snippet StateServiceSample.app.config

```xml
<serviceDebug includeExceptionDetailInFaults="False" />
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
```

If you start the service host with the defined configuration, an exception of type InvalidOperationException is thrown. The error message with the exception gives this error message: "Contract requires Session, but Binding 'BasicHttpBinding' doesn't support it or isn't configured properly to support it."

Not all bindings support all services. Because the service contract requires a session with the attribute [ServiceContract(SessionMode=SessionMode.Required)], the host fails because the configured binding does not support sessions.

As soon as you change the configuration to a binding that supports sessions (for example, the wsHttpBinding), the server starts successfully:

```xml
<endpoint address="" binding="wsHttpBinding"
          bindingConfiguration=""
          contract="Wrox.ProCSharp.WCF.IStateService">
</endpoint>
```

code snippet StateServiceSample.app.config

## Creating a Client Programmatically

Now a client application can be created. In the previous example, the client application was created by adding a service reference. Instead of adding a service reference, you can directly access the assembly containing the contract interface and use the ChannelFactory<TChannel> class to instantiate the channel to connect to the service.

The constructor of the class ChannelFactory<TChannel> accepts the binding configuration and endpoint address. The binding must be compatible with the binding defined with the service host, and the address defined with the EndpointAddress class references the URI of the running service.

The CreateChannel() method creates a channel to connect to the service. Then, you can invoke methods of the service, and you can see that the service instance holds state until the Close() method that has the IsTerminating operation behavior assigned is invoked:

```csharp
using System;
using System.ServiceModel;

namespace Wrox.ProCSharp.WCF
{
    class Program
    {
        static void Main()
        {
            var binding = new WSHttpBinding();
            var address = new EndpointAddress("http://localhost:8731/ +
                "Design_Time_Addresses/StateServiceSample/Service1/");

            var factory = new ChannelFactory<IStateService>(binding, address);

            IStateService channel = factory.CreateChannel();
            channel.Init(1);
            Console.WriteLine(channel.GetState());
            channel.SetState(2);
            Console.WriteLine(channel.GetState());
            channel.Close();
            factory.Close();
        }
    }
}
```

code snippet StateClient/program.cs

With the implementation of the service, you can apply the properties in the following table to the service methods, with the attribute OperationBehavior.

| OPERATION BEHAVIOR PROPERTY | DESCRIPTION |
| :--- | :--- |
| AutoDisposeParameters | By default, all disposable parameters are automatically disposed.
If the properties should not be disposed, you can set the property
AutoDisposeParameters to false. Then the sender is responsible for
disposing the parameters. |
| Impersonation | With the Impersonation property, the caller can be impersonated
and the method runs with the identity of the caller. |
| ReleaseInstanceMode | The InstanceContextMode defines the lifetime of the object
instance with the service setting. With the operation behavior
setting, you can override the setting based on the operation. The
ReleaseInstanceMode defines an instance release mode with
the enumeration ReleaseInstanceMode. The value None uses the
instance context mode setting. With the values BeforeCall,
AfterCall, and BeforeAndAfterCall you can define recycle times
with the operation. |
| TransactionScopeRequired | With the property TransactionScopeRequired, you can specify if a
transaction is required with the operation. If a transaction is required,
and the caller already flows a transaction, the same transaction is used.
If the caller doesn't flow a transaction, a new transaction is created. |
| TransactionAutoComplete | The TransactionAutoComplete property specifies
whether the transaction is completed automatically. If the
TransactionAutoComplete property is set to true, the transaction
is aborted if an exception is thrown. The transaction is committed if it is
the root transaction and no exception is thrown. |

## Error Handling

By default, the detailed exception information that occurs in the service is not returned to the client
application. The reason for this behavior is security. You wouldn't want to give detailed exception
information to a third party by using your service. Instead, an exception should be logged on the service
(which you can do with tracing and event logging), and an error with useful information should be returned
to the caller.

You can return SOAP faults by throwing a FaultException. Throwing a FaultException creates an
untyped SOAP fault. The preferred way of returning errors is to generate a strongly typed SOAP fault.

The information that should be passed with a strongly typed SOAP fault is defined with a data contract, as
shown with the StateFault class:

```csharp
[DataContract]
public class StateFault
{
    [DataMember]
```
