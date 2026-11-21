```
```csharp
[System.ServiceModel.OperationContractAttribute(...)]
decimal HowMuchWillItCost(int productID, int howMany);
}
...
public partial class ProductInformationClient :
    System.ServiceModel.ClientBase<ProductInformation>.ProductInformationService.
    IProductInformation,
    ProductInformationService.IProductInformation {
    public ProductInformationClient() {
    }

    public ProductInformationClient(string endpointConfigurationName) :
        base(endpointConfigurationName) {
    }

    public ProductInformationClient(string endpointConfigurationName, string
    remoteAddress) :
        base(endpointConfigurationName, remoteAddress) {
    }

    public ProductInformationClient(string endpointConfigurationName,
        System.ServiceModel.EndpointAddress remoteAddress) :
        base(endpointConfigurationName, remoteAddress) {
    }

    public ProductInformationClient(System.ServiceModel.Channels.Binding binding,
        System.ServiceModel.EndpointAddress remoteAddress) :
        base(binding, remoteAddress) {
    }

    public decimal HowMuchWillItCost(int productID, int howMany) {
        return base.Channel.HowMuchWillItCost(productID, howMany);
    }
}
```
```

The IProductInformation interface is similar to the interface you defined in the Web service, except that some of the attributes specify additional parameters. (The purpose of these parameters is beyond the scope of this chapter) The ProductInformation class implements this interface, as well as inheriting from the generic ClientBase class. The ClientBase class in the System.ServiceModel namespace provides the basic communications functionality that a client application requires to communicate with a Web service. The type parameter specifies the interface that the class implements. The ClientBase class provides the Channel property, which encapsulates an HTTP connection to a Web service. The various constructors for the ProductInformationClient class configure the channel to connect it to the endpoint that the Web service is listening on.

The client application can instantiate the ProductInformationClient class, specifying the endpoint to connect to, and then call the HowMuchWillItCost method. When this happens, the channel in the underlying ClientBase class packages up the information