
```
class EHost
{
    public static void Main()
    {
        ServiceHost objServiceHost;
        Uri baseAddress = new Uri("http://localhost:8080/service1");
        objServiceHost = new ServiceHost(typeof(MyCalculator.MyCalculator), baseAddress);
        objServiceHost.Open();
        Console.WriteLine("Service Started....");
        Console.ReadLine();
    }
}
```

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
<services>
<service type="WCFsampleGetCost.serviceGetCost">
<endpoint contract="WCFsampleGetCost.IServiceGetCost" binding="wsHttpBinding"/>
</service>
</services>
</system.serviceModel>
</configuration>
```

### Figure 15.6: Hosting the service

In the static void Main method we create an object of ServiceHost class and use the open method to host the service. We have used the URL object to define the address where the service will be hosted.

![](img/2f7f6d57daf7bad0a388e880ce82d059_307_0.png)

### Figure 15.7: Service Started

If you compile the project you will see something as shown in the above figure. This says that the service is up and running and ready to serve any WCF client. Now it's time to develop consumer which will consume this WCF service. Microsoft has provided a decent automation to generate the client. So below figure depicts the various steps.

![](img/2f7f6d57daf7bad0a388e880ce82d059_308_0.png)

### Figure 15.8: svcutil in action

Go to command prompt of Windows SDK and run the following command:

```
Svcutil <Service hosted URI>
```

In the above command <Service Hosted URI> is the URI on which the service is hosted. Once you run the command against the URI it will generate two files one is the config file and the other is the proxy. You can see in the above figure two files are generated serviceGetCost.cs and output.config file. With the help of these two files we will make our client.

You can see in the above figure we have made WCFClientGetCost project. In that we have added output.config and serviceGetCost.cs to the client project. We have renamed output.config to app.config. Once we have done with everything it's time to write the client code which calls the proxy which in turn will call the service hosted. In the above figure you can see we have the client code also. It's a simple code we first created the object of the data structure set the values. Then we create the object of the service and call the GetTotalCost function.

![](img/2f7f6d57daf7bad0a388e880ce82d059_309_0.png)

### Figure 15.9: Client code walkthrough

If everything is compiled and you run the server and client, you should get your output as shown below:

![](img/2f7f6d57daf7bad0a388e880ce82d059_309_1.png)

### Figure 15.10: Output of WCF service

> Note: You can find source code for GetCost service in 'WCFGetCost folder' in the CD.

## (I) What are the various ways of hosting a WCF service?

There are three major ways to host a WCF service:

- Self hosting the service in his own application domain. This we have already covered in the first section. The service comes in to existence when you create the object of ServiceHost class and the service closes when you call the Close of the ServiceHost class.

- Host in application domain or process provided by IIS Server.

- Host in Application domain and process provided by WAS (Windows Activation Service) Server.

> Note: This book does not cover the last hosting methodology provided. In the next question we will cover how to host a service in IIS process or application domain.

## (I) How do we host a WCF service in IIS?

Note: The best way to know how to host a WCF in IIS is by doing a small sample. So what we will do is host the same GetCost sample which was self hosted in the previous question.

First thing you will need is to create the SVC file which exposes the service class. SVC file contains the pointer to the class. You can see from the figure below the class attribute points to the class whose interface is exposed by the services.cs file. Also note the actual interface is in services.cs file. Below figure has both the files service.cs which has the class attribute which points to the service class and the interface which resides in services.cs file. We have taken the same sample which was self hosted in the previous question.

![](img/2f7f6d57daf7bad0a388e880ce82d059_310_0.png)

### Figure 15.11: The SVC file and the behind code

We also need to provide implementation for the interface. So we have made a class ServiceGetCost which has the actual implementation. Below figure shows the same in detail. In the below figure you can also see the solution files.

![](img/2f7f6d57daf7bad0a388e880ce82d059_311_0.png)

### Figure 15.12: Implementation of Service.svc.cs

We also need to specify the service type and endpoint in web.config file. Also note we have specified HTTP binding because we will be hosting the service on IIS.

![](img/2f7f6d57daf7bad0a388e880ce82d059_311_1.png)

### Figure 15.13: Web.config file for hosting service on IIS

Now that we are done with the coding part. We need to create the virtual directory in IIS. In the below figure in step 1 and step 2 we have shown how to create the virtual directory in IIS. One important thing to note while creating the virtual directory set the access permission to execute.

![](img/2f7f6d57daf7bad0a388e880ce82d059_312_0.png)

### Figure 15.14: IIS Configuration

In the third step we will publish the website to our virtual directory. Note the fourth step in which we have copied the svc file so that the service can be requested.

> Note: ASP.NET compilation has changed in ASP.NET 2.0. In 2.0 there is no concept of solution files. So if you want to have full compiled DLL, you need to publish the project to a virtual directory.

Once you have hosted the SVC file you can test the same by requesting the service.svc file. If everything works fine you will get something as shown in the below figure.

![](img/2f7f6d57daf7bad0a388e880ce82d059_313_0.png)

### Figure 15.15: IIS WCF client

Using the Svcutil.exe you will need to generate the proxy class and the config file. The proxy and config will be same as we had done for self hosting. The one important change is the address. The config file URL now points to the service.svc which is hosted on IIS. You can run the same client which we created for self hosting. The only change you will need to do is change the endpoint address.

```
C:\WINDOWS\system32\cmd.exe
The Product Name is Tooth Paste and total cost is 400
```

### Figure 15.16: Output of WCF client at IIS

LOL... You should get the same output which we had received for self hosting.

> Note: You can get the complete source code in CD in WCFIISGetCost folder.

## (I) What are the advantages of hosting WCF Services in IIS as compared to self hosting?

There are two main advantages of using IIS over self hosting:

### Automatic activation

IIS provides automatic activation that means the service is not necessary to be running in advance. When any message is received by the service it then launches and fulfills the request. But in case of self hosting the service should always be running.

### Process recycling

If IIS finds that a service is not healthy that means if it has memory leaks etc, IIS recycles the process. Ok let us try to understand what is recycling in IIS process. For every browser instance a worker process is spawned and the request is serviced. When the browser disconnects the worker process stops and you lose all information. IIS also restarts the worker process. By default the worker process is recycled at around 120 minutes. So why does IIS recycle? By restarting the worker process it ensures any bad code or memory leak do not cause issue to the whole system.

In case of self hosting both the above features you will need to code yourself. Lot of work right!! That's why IIS is the best option for hosting services until you are really doing something custom.

Below figure shows where the recycle option is located in IIS. You need to click on the DefaultAppPool and then Properties.

![](img/2f7f6d57daf7bad0a388e880ce82d059_314_0.png)

### Figure 15.17: IIS recycle option

## (I) What are the major differences between services and Web services?
