to make you a Web services developer, but we are going to develop a simple Web service here to illustrate some basic concepts. Understanding the basic development of a Web service will help you write your client applications. Our Web application will consist of two Web services: Primes and DataSupplier. The first supplies prime numbers, the second supplies data sets. Primes is typical of services that do a large amount of processing to generate a small amount of data. DataSupplier is just the opposite, generating a large amount of data from a small amount of processing.

# 6.5.2 A Web Services Application

To create a Web service, we start a new project in the IDE and choose ASP.NET Web Service, as shown in Figure 6.31.

Creating the project creates a Web site. This site is created at the location we specified in the New Project dialog box. It cannot reside on a device, nor can the project be a Smart Device Application project. A Web service cannot run on a mobile device because, currently, the lack of a fixed IP address for a device and the processing power and regular availability required by a Web service preclude this. It is the clients of Web services that can run on mobile devices.

![](bbox=[0.13, 0.5, 0.83, 0.86])

Figure 6.31: Creating a New Web Service