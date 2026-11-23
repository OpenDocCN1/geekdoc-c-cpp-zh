
| SERVICEBEHAVIOR PROPERTY | DESCRIPTION |
| :--- | :--- |
| IncludeExceptionDetailInFaults | With .NET, errors show up as exceptions. SOAP defines that a SOAP fault is returned to the client in the case the server has a problem. For security reasons, it's not a good idea to return details of server-side exceptions to the client. Thus, by default, exceptions are converted to unknown faults. To return specific faults, throw an exception of type FaultException. For debugging purposes, it can be helpful to return the real exception information. This is the case when changing the setting of IncludeExceptionDetailInFaults to true. Here a FaultException<TDetail> is thrown where the original exception contains the detail information. |
| MaxItemsInObjectGraph | With the property MaxItemsInObjectGraph, you can limit the number of objects that are serialized. The default limitation might be too low if you serialize a tree of objects. |
| ValidateMustUnderstand | The property ValidateMustUnderstand set to true means that the SOAP headers must be understood (which is the default). |

To demonstrate a service behavior, the interface `IStateService` defines a service contract with two operations to set and get state. With a stateful service contract, a session is needed. That's why the `SessionMode` property of the service contract is set to `SessionMode.Required`. The service contract also defines methods to initiate and close the session by applying the `IsInitiating` and `IsTerminating` properties to the operation contract:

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

The service contract is implemented by the class `StateService`. The service implementation defines the `InstanceContextMode`. `PerSession` to keep state with the instance:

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

Now the binding to the address and protocol must be defined. Here, the basicHttpBinding is assigned to the endpoint of the service:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
<services>
<service behaviorConfiguration="StateServiceSample.ServiceBehavior"
         name="Wrox.ProSharp.WCF.StateService">
<endpoint address=""
          binding="basicHttpBinding"
          bindingConfiguration="**"
          contract="Wrox.ProSharp.WCF.IStateService" />
<endpoint address="mex"
          binding="mexHttpBinding"
          contract="IMetadataExchange" />
<host>
<baseAddresses>
<add baseAddress="http://localhost:8731/Design_Time_Addresses/StateServiceSample/Service1/" />
</baseAddresses>
</host>
</service>
</services>
<behaviors>
<serviceBehaviors>
<behavior name="StateServiceSample.ServiceBehavior">
<serviceDebug includeExceptionDetailInFaults="False" />
<serviceMetadata httpGetEnabled="True" />
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

If you start the service host with the defined configuration, an exception of type InvalidOperationException is thrown. The error message gives this error message: Contract Requires Session, but Binding 'basicHttpBinding' Doesn't Support it or Hasn't Configured Properly to Support It.

Not all bindings support all services. Because the service contract requires a session with the attribute [ServiceContract (SessionMode=SessionMode.Required)], the host fails because the configured binding does not support sessions.

As soon as you change the configuration to a binding that supports sessions (for example, the wsHttpBinding), the server starts successfully:

```xml
<endpoint address="" binding="wsHttpBinding"
          bindingConfiguration="*"
          contract="Wrox.ProSharp.WCF.IStateService" />
```

With the implementation of the service, you can apply the properties in the following table to the service methods, with the attribute OperationBehavior.

| OPERATIONBEHAVIOR PROPERTY | DESCRIPTION |
|---|---|
| AutoDisposeParameters | By default, all disposable parameters are automatically disposed. If the parameters should not be disposed, you can set the property AutoDisposeParameters to false. Then the sender is responsible for disposing the parameters. |
| Impersonation | With the Impersonation property, the caller can be impersonated, and the method runs with the identity of the caller. |
| ReleaseInstanceMode | The InstanceContextMode defines the lifetime of the object instance with the service behavior setting. With the operation behavior setting, you can override the setting based on the operation. The ReleaseInstanceMode defines an instance release mode with the enumeration ReleaseInstanceMode. This mode defines when to recycle the instance object. The setting. With the values BeforeCall, AfterCall, and BeforeAndAfterCall, you can define recycle times with the operation. |
| TransactionScopeRequired | With the property TransactionScopeRequired, you can specify if a transaction is required with the operation. If a transaction is required, and the caller already flows a transaction, the same transaction is used. If the caller doesn't flow a transaction, a new transaction is created. |
| TransactionAutoComplete | The TransactionAutoComplete property specifies whether the transaction should complete automatically. If the TransactionAutoComplete property is set to true, the transaction is aborted if an exception is thrown. The transaction is committed if it is the root transaction and no exception is thrown. |

## BINDING

A binding describes how a service wants to communicate. With binding, you can specify the following features:

- Transport protocol
- Security
- Encoding format
- Transaction flow
- Reliability
- Shape change
- Transport upgrade

## Standard Bindings

A binding is composed of multiple binding elements that describe all binding requirements. You can create a custom binding or use one of the predefined bindings that are shown in the following table.

**BasicHttpBinding** BasicHttpBinding is the binding for the broadest interoperability, the first-generation web services. Transport protocols used HTTP or HTTPS; security is available only from the transport protocol.

**WSHttpBinding** WSHttpBinding is the binding for the next-generation web services, platforms that implement SOAP extensions for security, reliability, and transactions. The transports used are HTTP or HTTPS; for security the WS-Security specifications are used; for transactions, WS-Transactions are supported; as has been the case with the WS-Context, WS-Addressing, and WS-BusinessActivity specifications; reliable messaging is supported with an implementation of WS-ReliableMessaging. WS-Profile also is supported Message Transmission Optimization Protocol (MTOM) encoding for sending attachments. You can find specifications for the WS-* standards at http://www.oasis-open.org.

**WS2007HttpBinding** WS2007HttpBinding derives from the base class WSHttpBinding and supports security, reliability, and transaction specifications defined by Organization for the Advancement of Structured Information Standards (OASIS). This class offers newer SOAP standards.

**WSHttpContextBinding** WSHttpContextBinding derives from the base class WSHttpBinding and adds support for a context without using cookies. This binding adds a ContextBindingElement to exchange context information. The context binding element was needed with Workflow Foundation 3.0.

**WebHttpBinding** This binding is used for services that are exposed through HTTP requests instead of SOAP requests. This is useful for scripting clients—for example, ASP.NET AJAX.

**WSFederationHttpBinding** WSFederationHttpBinding is a secure and interoperable binding that supports sharing identities across multiple systems for authentication and authorization.

**WSDualHttpBinding** The binding WSDualHttpBinding, in contrast to WSHttpBinding, supports duplex messaging.

**NetTcpBinding** All standard bindings prefixed with the name Net use a binary encoding used for communication between .NET applications. This encoding is faster than the text encoding with WSxx bindings. The binding NetTcpBinding uses the TCP/IP protocol.

**NetTcpContextBinding** Similar to WSHttpContextBinding, NetTcpContextBinding adds a ContextBindingElement to exchange context with the SOAP header.

**NetHttpBinding** This is a new binding with .NET 4.5 to support the Web Socket transport protocol.

**NetPeerTcpBinding** NetPeerTcpBinding provides a binding for peer-to-peer communication.

**NetNamedPipeBinding** NetNamedPipeBinding is optimized for communication between different processes on the same system.

**NetMsmqBinding** The binding NetMsmqBinding brings queued communication to WCF. Here, the messages are sent to the message queue.

**MsmqIntegrationBinding** MsmqIntegrationBinding is the binding for existing applications that uses message queuing. In contrast, the binding NetMsmqBinding requires WCF applications both on the client and server.

**CustomBinding** With a CustomBinding the transport protocol and security requirements can be completely customized.
