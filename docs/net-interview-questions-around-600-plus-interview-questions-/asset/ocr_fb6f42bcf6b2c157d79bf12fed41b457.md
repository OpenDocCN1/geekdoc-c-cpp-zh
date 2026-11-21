In the below sample we have marked the structure productdata to be serialized.

```
[ServiceContract()]
public interface IServiceGetCost
{
    [OperationContract]
    string GetTotalCost(productData objProductData);
}

[DataContract()]
public struct productData
{
    [DataMember] public int Qty;
    [DataMember] public string strProductName;
    [DataMember] public double costPerProduct;
}

public class ...
{
    public string GetTotalCost(productData objProductData)
    {
        double totalCost = objProductData.Qty * objProductData.costPerProduct;
        return " The Product Name is " + objProductData.strProductName +
        "and total cost is " + totalCost.ToString();
    }
}
```

# Figure 15.5 : The Service class

As data contract are all about serialization you need to import System.Runtime.Serialization name space.

In the next step we implement the GetTotalCost function. It just returns a simple string with product name and the total cost of all products.

Once our service class is done its time to host this service. There are various ways of hosting a WCF service we will look in the same in the next question. For the current example we will host in their own process.

Hosting the WCF service needs two things one is the config file and second is the hosting code on startup. Because we are hosting this service in its own application process this needs to be a windows application. So first let’s have a look what entries do we need to make in the App.config file. In the above figure everything is clear but let’s understand all the section defined in the App.config file.

In the configuration section we need to add a new section <system.serviceModel>. The most important part of <system.serviceModel> is the endpoint tag. As said in the previous answer End point gives three important answers Where, What and How. In short where is the service, what the contract of the service is and how do we communicate with the service.

In the above code snippet we have only defined the contract i.e. what and how that is bindings. The where is defined in the application entry point static void main ().

So the contract attribute defines the interface and binding says that the end clients can communicate using “HTTP” protocol.