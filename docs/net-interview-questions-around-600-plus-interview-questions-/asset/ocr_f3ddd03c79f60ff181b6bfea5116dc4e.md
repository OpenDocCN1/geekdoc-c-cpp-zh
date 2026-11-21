![](bbox=[0.103, 0.071, 0.947, 0.428])

# Figure 15.9 : Client code walkthrough

If everything is compiled and you run the server and client, you should get your output as shown below:

![](bbox=[0.205, 0.535, 0.875, 0.59])

# Figure 15.10 : Output of WCF service

> Note : You can find source code for GetCost service in 'WCFGetCost folder in the CD.

# (I) What are the various ways of hosting a WCF service?

There are three major ways to host a WCF service :

+   Self hosting the service in his own application domain. This we have already covered in the first section. The service comes in to existence when you create the object of ServiceHost class and the service closes when you call the Close of the ServiceHost class.

+   Host in application domain or process provided by IIS Server.

+   Host in Application domain and process provided by WAS (Windows Activation Service) Server.

> Note : This book does not cover the last hosting methodology provided. In the next question we will cover how to host a service in IIS process or application domain.