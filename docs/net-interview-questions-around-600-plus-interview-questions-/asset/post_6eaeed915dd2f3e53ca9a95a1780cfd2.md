
![](img/2f7f6d57daf7bad0a388e880ce82d059_303_0.png)

Figure 15.3 : Endpoint Architecture

Note : You can also remember the end point by ABC where A stands for Address, B for bindings and C for Contract.

## (A) Which specifications does WCF follow?

WCF supports specifications defined by WS.* specifications. WS.* specifications are defined together by Microsoft, IBM, SUN and many other big companies so that they can expose their service through a common protocol. WCF supports all specifications defined. We will understand them one by one.

Messaging (WS-Addressing): SOAP is the fundamental protocol for web services. WS-Addressing defines some extra additions to SOAP headers which makes SOAP free from underlying transport protocol. One of the good things about Message transmission is MTOM, also termed as Message Transmission Optimization Mechanism. They optimize transmission format for SOAP messages in XML-Binary format using XML optimized packaging (XOP). Because the data will be sent in binary and optimized format it will give us huge performance gain.

Security (WS-Security, WS-Trust and WS-SecureConversation) : All the three WS-* define authentication, security, data integrity and privacy features for a service.

Reliability (WS-ReliableMessaging) : This specification ensures end-to-end communication when we want SOAP messages to be traversed to and fro many times.

Transactions (WS-Coordination and WS-AtomicTransaction) : These two specifications enable transactions with SOAP messages.

Metadata (WS-Policy and WS-Metadataexchange) : WSDL is an implementation of WS-MetadataExchange protocol. WS-Policy defines more dynamic features of a service which can not be expressed by WSDL.

We have stressed on the WS-* specification as it's a specification which a service has to follow to be compatible with other languages. Because WCF follows WS-* specifications, other languages like JAVA, C++ can also exploit features like Messaging, Security, Reliability and transactions written in C# or VB.NET. This is the biggest achievement of WCF to integrate the above features with other languages.

Note : During the interview the interviewer expects that you know what WS-* specifications are supported by WCF and its advantages with respect to interacting with other languages.

## (A) What are the main components of WCF?

We need to define three main components in WCF :

- Service class.
- Hosting environment
- End point

### (I) Can you explain how End points, Contract, Address and Bindings are done in WCF?

### (I) What is a service class?

### (I) What is a service contract, operation contract and Data Contract?

Note : This section will answer all the questions above. The best way to understand the above concepts is to do a sample.

In this example we will make a simple service which displays the total cost of the complete product group. In simple words this service will take three parameters per product cost, number of products and the product name. In return the service will return the total cost of all the products by multiplying number of products * cost per product. As we go ahead in this explanation we will try to understand all the terminologies which are asked in the above question.

First you need to create a WinFX service project. You can see in the below figure we have selected the WinFX project.

In this project we add a new class and name it as “serviceGetCost.cs”. This class will have our core implementation and this is the class which has all the action. The service class which has to be exposed to the external client. We need to use the ServiceContract attribute to mark it as a service class.

Service Contract attribute defines which application interface will be exposed as a service.

You can see in the below code snippet we have made an interface and marked it as Service Contract. It's not essential that you need to use an interface and you can also use a simple class and mark it as Service but an interface represents a contract and does not have implementation. In short they stand at a very high level of abstraction. So as a good design practice using an interface to represent a service contract makes more sense.

The next thing to note is the OperationContract attribute.

![](img/2f7f6d57daf7bad0a388e880ce82d059_305_0.png)

Figure 15.4 : Create new WinFX Service class

OperationContract dictates which methods should be exposed to the external client using this service. It defines individual exchange, or request and replies. In the current sample we have defined GetTotalCost method which will be used by the end client to get the total cost results.

The next thing to note in the code snippet is the DataContract attribute. In the previous two steps we have exposed the class as a service by using ServiceContract and methods by using OperationContract. Every operation will definitely do some kind of data transfer.

Data Contract attributes define which kind of complex data will be exchanged between the client and the service. They determine which parameters to be serialized.

When you are using simple data types like int, bool etc., it's not necessary that you need to mark the data contract attribute. Because you will always find matching types on the client. But complex structure like the one shown in the below code snippet you will need to define a data contract. Remember data contract defines how this data will be passed during transmission. In short data contract attribute defines how data will be serialized during transmission.

> Note : Some interviewers really get impressed if you say Data Contract defines how the data will be serialized during transmission. This sentence will really show the depth of understanding the Data Contract concept.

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

Figure 15.5 : The Service class

As data contracts are all about serialization you need to import System.Runtime.Serialization namespace.

In the next step we implement the GetTotalCost function. It just returns a simple string with product name and the total cost of all products.

Once our service class is done it's time to host this service. There are various ways of hosting a WCF service we will look at the same in the next question. For the current example we will host in its own process.

Hosting the WCF service needs two things: one is the config file and the second is the hosting code on startup. Because we are hosting this service in its own application process this needs to be a Windows application. So first let's have a look what entries do we need to make in the App.config file. In the above figure everything is clear but let's understand all the sections defined in the App.config file.

In the configuration section we need to add a new section <system.serviceModel>. The most important part of <system.serviceModel> is the endpoint tag. As mentioned in the previous answer endpoint gives three important answers Where, What and How. In short where is the service, what the contract of the service is and how do we communicate with the service.

In the above code snippet we have only defined the contract i.e., what and how, that is, bindings. The where is defined in the application entry point static void Main().

So the contract attribute defines the interface and binding says that the end clients can communicate using "HTTP" protocol.
