# Service and Operation Contracts

The service contract defines the operations the service can perform. The attribute ServiceContract is used with interfaces or classes to define a service contract. The methods that are offered by the service have the attribute OperationContract applied, as you can see with the interface IRoomService:

```
[ServiceContract]
public interface IRoomService
{
    [OperationContract]
    bool ReserveRoom(RoomReservation roomReservation);
}
```

The possible properties that you can set with the ServiceContract attribute are described in the following table.

| SERVICECONTRACT PROPERTY | DESCRIPTION |
|---|---|
| ConfigurationName | This property defines the name of the service configuration in a configuration file. |
| CallbackContract | When the service is used for duplex messaging, the property CallbackContract defines the contract that is implemented in the client. |
| Name | The Name property defines the name for the <portType> element in the WSDL. |
| Namespace | The Namespace property defines the XML namespace for the <portType> element in the WSDL. |
| SessionMode | With the SessionMode property, you can define whether sessions are required for calling operations of this contract. The possible values Allowed, NotAllowed, and Required are defined with the SessionMode enumeration. |
| ProtectionLevel | The ProtectionLevel property defines whether the binding must support protecting the communication. Possible values defined by the ProtectionLevel enumeration are None, Sign, and EncryptAndSign. |

With the OperationContract, you can specify properties, as shown in the following table.

| OPERATIONCONTRACT PROPERTY | DESCRIPTION |
|---|---|
| Action | WCF uses the Action of the SOAP request to map it to the appropriate method. The default value for the Action is a combination of the contract XML namespace, the name of the contract, and the name of the operation. If the message is a response message, Response is added to the Action string. You can override the Action value by specifying the Action property. If you assign the value "*", the service operation handles all messages. |
| ReplyAction | Whereas Action sets the Action name of the incoming SOAP request, ReplyAction sets the Action name of the reply message. |
| AsyncPattern | If the operation is implemented by using an asynchronous pattern, set the AsyncPattern property to true. The async pattern is discussed in Chapter 21, "Threads, Tasks, and Synchronization". |
| IsInitiating | If the contract consists of a sequence of operations, the initiating operation should have the IsInitiating property assigned to it; the last operation of the sequence needs the IsTerminating property assigned. |
| IsTerminating | The initiating operation starts a new session; the server closes the session with the terminating operation. |