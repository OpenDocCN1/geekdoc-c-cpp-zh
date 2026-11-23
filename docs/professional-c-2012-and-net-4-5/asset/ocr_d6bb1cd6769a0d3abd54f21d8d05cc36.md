| OPERATIONCONTRACT PROPERTY | DESCRIPTION |
| :--- | :--- |
| IsOneWay | With the `IsOneWay` property set, the client does not wait for a reply message. Callers of a one-way operation have no direct way to detect a failure after sending the request message. |
| Name | The default name of the operation is the name of the method the operation contract is assigned to. You can change the name of the operation by applying the `Name` property. |
| ProtectionLevel | With the `ProtectionLevel` property, you define whether the message should be signed or encrypted and signed. |

With the service contract, you can also define the requirements that the service has from the transport with the attribute `[DeliveryRequirements]`. The property `RequireOrderedDelivery` defines that the messages sent must arrive in the same order. With the property `queuedDeliveryRequirements`, you can define that the message should be sent in a disconnected mode, for example, by using Message Queuing (covered in Chapter 47, “Message Queuing”).

# Message Contract

A message contract is used if complete control over the SOAP message is needed. With the message contract, you can specify what part of the message should go into the SOAP header and what belongs in the SOAP body. The following example shows a message contract for the class `ProcessPersonRequestMessage`. The message contract is specified with the attribute `MessageContract`. The header and body of the SOAP message specified with the attributes `MessageHeader` and `MessageBodyMember`. By specifying the `Position` property, you can define the element order within the body. You can also specify the protection level for header and body fields.

```
[MessageContract]
public class ProcessPersonRequestMessage
{
    [MessageHeader]
    public int employeeId;

    [MessageBodyMember(Position=0)]
    public Person person;
}
```

The class `ProcessPersonRequestMessage` is used with the service contract defined with the interface `IProcessPerson`:

```
[ServiceContract]
public interface IProcessPerson
{
    [operationContract]
    public PersonResponseMessage ProcessPerson(ProcessPersonRequestMessage message);
}
```

Another contract that is important for WCF services is the fault contract. This contract is discussed in the next section with Error Handling.

# Fault Contract

By default, the detailed exception information that occurs in the service is not returned to the client application. The reason for this behavior is security. You wouldn’t want to give detailed exception information to a third party by using your service. Instead, the exception should be logged on the service (which you can do with tracing and event logging), and an error with useful information should be returned to the caller.