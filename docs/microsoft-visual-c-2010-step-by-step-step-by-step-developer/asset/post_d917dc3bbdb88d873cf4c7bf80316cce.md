
```
<endpoint address="http://localhost:4500/ProductInformationService/Service.svc"
binding="wsHttpBinding" bindingConfiguration="WsHttpBinding_IProductInformation"
contract="ProductInformationService.IProductInformation"
name="WsHttpBinding_IProductInformation">
<identity>
<usePrincipalName value="YourComputer\\YourName" />
</identity>
</endpoint>
</client>
```

- 15. After the closing `</client>` tag, add the `<behaviors>` section shown here in bold:

```
<client>
...
</client>
<behaviors>
<endpointBehaviors>
<behavior name="WebBehavior">
<webHttp />
</behavior>
</endpointBehaviors>
</behaviors>
</client>
```

This code defines the WebBehavior behavior referenced by the client endpoint. It specifies that the client should connect to the Web service by using the webHttp behavior expected by the REST Web service.

- 16. On the Debug menu, click Start Without Debugging.

- 17. When the Product Details form appears, in the Product ID text box type 10; in the How Many text box, type 5; and then click Calculate Cost. The total cost should be displayed (155 currency units). This verifies that the SOAP Web service is still working.

- 18. Click Get Product. The details for Ikura should appear in the labels on the form, as shown in the following image:

![](img/d9ef2aad03011fc9c19e1bfdac39751d_744_0.png)

- 19. Experiment with other product IDs. Note that if you specify a product ID that does not exist, the Web service returns a “Bad Request” exception.

- 20. Close the Product Details form when you have finished.

In this chapter, you saw how to use Visual Studio to build two different styles of Web service: SOAP and REST. You also saw how to build client applications that can consume these different styles of Web service.

You have now completed all the exercises in this book. Hopefully, you are thoroughly conversant with the C# language and understand how to use Visual Studio 2010 to build professional applications. However, this is not the end of the story. You have jumped the first hurdle, but the best C# programmers learn from continued experience, and you can gain this experience only by building C# applications. As you do so, you will discover new ways to use the C# language and the many features available in Visual Studio 2010 that I have not had space to cover in this book. Also, remember that C# is an evolving language. Back in 2001, when we wrote the first edition of this book, C# introduced the syntax and semantics necessary for you to build applications that made use of .NET Framework 1.0. Some enhancements were added to Visual Studio and .NET Framework 1.1 in 2003, and then in 2005, C# 2.0 emerged with support for generics and .NET Framework 2.0. C# 3.0 added numerous features such as anonymous types, lambda expressions, and most significantly, LINQ. And now C# 4.0 has extended the language further with support for named arguments, optional parameters, contra and covariant interfaces, and integration with dynamic languages. What will the next version of C# bring? Watch this space!

## Chapter 29 Quick Reference

| To | Do this |
| :--- | :--- |
| Create a SOAP Web service | Use the WCF Service template. Define a service contract that specifies the Web methods exposed by the Web service by creating an interface with the `ServiceContract` attribute. Tag each method with the `OperationContract` attribute. Create a class that implements this interface. Configure the service to use the `wsHttpBinding` binding. |
| Create a REST Web service | Use the WCF Service template. Define a service contract that specifies the Web methods exposed by the Web service by creating an interface with the `ServiceContract` attribute. Tag each method with the `OperationContract` attribute and the `WebGet` attribute, which specifies the URI template for invoking the method. Create a class that implements this interface. Configure the service to use the `webHttpBinding`, and specify the `webHttp` behavior for the service endpoint. |
| Display the description of a SOAP Web service | Right-click the .svc file in Solution Explorer, and click View in Browser. Internet Explorer runs, moves to the Web service URL, and displays a page describing how to create a client application that can access the Web service. Click the WSDL link to display the WSDL description of the Web service. |
| Pass complex data as Web method parameters and return values | Define a class to hold the data, and tag it with the DataContract attribute. Ensure that each item of data is accessible either as a public field or through a public property that provides get and set access. Ensure that the class has a default constructor (which might be empty). |
| Create a proxy class for a SOAP Web service in a client application | On the Project menu, click Add Service Reference. Type the URL of the Web service in the Address text box at the top of the dialog box, and then click Go. Specify the namespace for the proxy class, and then click OK. |
| Create a proxy class for a REST Web service in a client application | Create a class that inherits from the ClientBase generic class, and specify the interface that defines the service contract as the type parameter. Implement this interface, and use the Channel property inherited from the ClientBase class to send requests to the Web service. |
| Invoke a Web method | Create an instance of the proxy class. Call the Web method by using the proxy class. |

## Appendix Interoperating with Dynamic Languages

After completing this chapter, you will be able to:

- - Explain the purpose of the Dynamic Language Runtime.
- - Use the dynamic keyword to reference objects implemented by using dynamic languages, and invoke methods on these objects.

Interoperability between code written by using managed languages has been a key feature of the Microsoft .NET Framework ever since its inception. The idea is that you can build a component using the language of your choice, compile it into an assembly, reference the assembly from your application, and then access the component from code in your application. Your application might be built by using a different language from the component, but this does not matter. The compilers for each of the managed languages (Visual C#, Visual Basic, Visual C++, Visual F#, and so on) all convert code written by using these languages into another language called MSIL, or Microsoft Intermediate Language. When you run an application, the .NET Framework runtime converts the MSIL code into machine instructions and then runs them. The result is that the .NET Framework does not actually know, nor even care, what language you originally used. If you really want to, you can write your applications by using MSIL rather than C#, although this would be a real shame!

However, not all modern computer languages are compiled. There are a large number of interpreted scripting languages currently in use. Two of the most common examples that have appeared outside of the Microsoft domain are Ruby and Python. In earlier releases of the .NET Framework, it was never a straightforward matter to incorporate code written by using languages such as these into managed applications, and the result was often applications that were difficult to understand and maintain. The .NET Framework 4.0 has addressed this issue with the Dynamic Language Runtime, which is the subject of this brief appendix.

> **Note** This appendix assumes you are familiar with either Ruby or Python. It does not attempt to teach you about these languages. Additionally, this appendix does not contain any exercises. If you want to run the code shown in this chapter, you must download and install the most recent builds of IronRuby or IronPython from the CodePlex Web site at http://www.codeplex.com. IronPython and IronRuby are full implementations of the Python and Ruby languages that include extensions enabling them to instantiate objects defined in the .NET Framework. They are fully compatible with the most recent open source versions of these languages, and you can use them to run existing Python and Ruby scripts unchanged.
