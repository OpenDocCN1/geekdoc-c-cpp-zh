The project is created with one Web services page already in place, WebForm1.aspx. Each .aspx page, referred to as a *service*, can have one or more classes defined within it, and one application can have as many pages as it needs. When we open the generated sample code from WebForm1, shown in Listing 6.22, we see a single class with just one method defined but commented out.

# LISTING 6.22: A Web Method

```
// WEB SERVICE EXAMPLE
// The HelloWorld() example service
// returns the string Hello World
// Uncomment the following lines then
// save and build the project
// To test this Web Service, press F5

//
[WebMethod]
// public string HelloWorld()
// {
//     return "Hello World";
// }
```

A class method is made visible to clients by adding the WebMethod attribute. Simply making a method public is not enough to make it accessible to the client. Any method that does not have the WebMethod attribute can be invoked from within the class or by assembly but not from a client.

For our first service, Primes, we choose something that dovetails nicely with the inherent strengths and avoids one of the common weaknesses of Web services. Specifically, the service involves complex processing and a small amount of data exchange. The service is located in an .asmx page named Primes.asmx that we add to the project. The Primes service implements just one class, Primes, which has just one method, GetFloorPrime, which returns the largest prime number less than or equal to a given number.

The code for the Primes service, that is, all the code on the .aspx page, is shown in Listing 6.23.

# LISTING 6.23: The Primes Web Services Class

```
using System;
using System.Collections;
using System.ComponentModel;
using System.Data;
using System.Diagnostics;
using System.Web;
```