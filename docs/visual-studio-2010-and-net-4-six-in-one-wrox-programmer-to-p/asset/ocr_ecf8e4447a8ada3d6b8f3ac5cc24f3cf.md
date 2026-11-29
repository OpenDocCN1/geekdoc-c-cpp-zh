to do, rather than how it is to be done. Also, you can define the service operations and even the implementation of the service operations declaratively.

# Defining the Service Contract

Consider the following service contract implemented programmatically:

```
public interface IWCFService
{
    String GetAddress(String customerID);
}
```

You can now use declarative programming in WCF .NET 4 and define the same service contract, as shown in the following code snippet:

```
<ServiceContract Name="IWCService">
    <OperationContract Name="GetAddress">
        <OperationArgument Name="input" Type="p:String" />
        <OperationArgument Name="Result" Direction="Out" Name="Result"
        Type="p:String" />
    </OperationContract>
</ServiceContract>
```

Note that the <ServiceContract> element shown in this code snippet is used to specify the name of the service contract. The <OperationContract> element is used to expose one or more operations. In essence, it is used to specify one or more operations that are exposed by the service.

Now, you can use parameters for your operations, right? The GetAddress() method accepts a string argument — the customerID. The method returns the address of the customer represented by the customerID passed as parameter to the method.

To represent the parameters or arguments of an operation, you must use the <OperationArgument> element. Essentially, you would have one service contract element with one or more operation contracts, with the operation contracts, in turn, having one or more operation argument elements. Note that the direction attribute denotes whether the argument is an input or an output.

Once you have defined the service contract, you must define how the contract would be projected — that is, what protocols should the consumers of the service contract use, and so on. Here is how you can do this for the service contract defined earlier:

```
<Service.KnownProjections>
    <SoapContextProjection x:Name="TWCFServicesSoapProjection">
        <ServiceContract x:Name="IWCFService">
            <OperationContract Name="GetAddress" x:Name="GetAddress">
                <OperationArgument Name="customerID" Type="p:String" />
                <OperationArgument Name="Result" Direction="Out" Name="Result"
                Type="p:String" />
            </OperationContract>
        </ServiceContract>
    </SoapContextProjection>
</Service.KnownProjections>
```