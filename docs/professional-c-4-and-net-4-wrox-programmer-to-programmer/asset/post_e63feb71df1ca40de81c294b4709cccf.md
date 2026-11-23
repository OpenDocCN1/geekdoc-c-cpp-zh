
Hosting remote objects in ASP.NET only supports well-known objects—client-activated objects are not possible.

## CLASSES, INTERFACES, AND SOAPSUDS

In the .NET Remoting examples you have seen so far, you have always copied the assembly of the remote object not only to the server but also to the client application. This way the MSIL code of the remote object is on both the client and the server system, although in the client application only the metadata is needed. However, copying the remote object assembly means that it's not possible for the client and the server to be programmed independently. A much better way to use just the metadata is to use interfaces or the Soapsuds.exe utility instead.

## Interfaces

You get a cleaner separation of the client and server code by using interfaces. An interface simply defines the methods without implementation. This way the contract (the interface) is separated from the implementation, and just the contract is needed on the client system. Here are the necessary steps for using an interface:

- 1. Define an interface that will be placed in a separate assembly.
- 2. Implement the interface in the remote object class. To do this, the assembly of the interface must be referenced.
- 3. On the server side no more changes are required. The server can be programmed and configured in the usual way.
- 4. On the client side, reference the assembly of the interface instead of the assembly of the remote class.
- 5. The client can now use the interface of the remote object rather than the remote object class. The object can be created using the Activator class as it was done earlier. You can't use the new operator in this way, because the interface itself cannot be instantiated.

The interface defines the contract between the client and server. The two applications can now be developed independently of each other. If you also stick to the old COM rules about interfaces (that interfaces should never be changed), you will not have any versioning problems.

## Soapsuds

You can also use the Soapsuds utility to get the metadata from an assembly if an HTTP channel and the SOAP formatter are used. Soapsuds can convert assemblies to XML schemas and XML schemas to wrapper classes — it also works in the other direction.

The following command converts the type Hello from the assembly RemoteHello to the assembly HelloWrapper, where a transparent proxy is generated that calls the remote object:

```
soapsuds -types:Wrox.ProCSharp.Remoting.Hello,RemoteHello -oa:HelloWrapper.dll
```

With Soapsuds you can also get the type information directly from a running server, if the HTTP channel and the SOAP formatter are used:

```
soapsuds -url:http://localhost:6792/Hello/hi.wsdl -oa:HelloWrapper.dll
```

In the client, you can now reference the generated assembly instead of the original one. Some of the Soapsuds options are listed in the following table.

| OPTION | DESCRIPTION |
| :--- | :--- |
| -url | Retrieve schema from the specified URL |
| -proxyurl | If a proxy server is required to access the server, specify the proxy with this option |
| -types | Specify a type and assembly to read the schema information from it |
| -is | Input schema file |
| -ia | Input assembly file |
| -os | Output schema file |
| -oa | Output assembly file |

## ASYNCHRONOUS REMOTING

If server methods take some time to complete and the client needs to do some different work at the same time, it isn't necessary to start a separate thread to make the remote call. By making an asynchronous call, you cause the method to start but return immediately to the client. Asynchronous calls can be made on a remote object, as they are made on a local object with the help of a delegate. With methods that don't return a value, you can also use the OneWay attribute.

## Using Delegates with .NET Remoting

To make an asynchronous method, you can use a delegate with the same argument and return value as the Greeting() method of the remote object. The generic Func<T> and Action<T> delegates are very helpful with this. The Greeting() method requires a string parameter that returns a string type, Func<string, string>. This is the delegate definition to invoke this method. You start the Greeting() call using the BeginInvoke() method of the delegate. The second argument of BeginInvoke() is an AsyncCallback instance that defines the method HelloClient.CallBack(). It is called when the remote method is finished. In the CallBack() method, the remote call is finished using EndInvoke():

```
using System;
using System.Runtime.Remoting;
namespace Wrox.ProCSharp.Remoting
{
    public class HelloClient
    {
        private static string greeting;
        public static void Main()
        {
            RemotingConfiguration.Configure("HelloClient.exe.config");
            Hello obj = new Hello();
            if (obj == null)
            {
                Console.WriteLine("could not locate server");
                return;
            }
            Func<string, string> d = new Func<string, string>(obj.Greeting);
            IAsyncResult ar = d.BeginInvoke("Stephanie", null, null);
            // do some work and then wait
            ar.AsyncWaitHandle.WaitOne();
            string greeting = null;
            if (ar.IsCompleted)
{
    greeting = d.EndInvoke(ar);
    }
}
Console.WriteLine(greeting);
}
}
```

You can find more information about delegates in Chapter 8, “Delegates, Lambdas, and Events,” and about using delegates asynchronously in Chapter 20, “Threads, Tasks, and Synchronization.”

## OneWay Attribute

A method that has a void return and only input parameters can be marked with the OneWay attribute. The OneWay attribute (defined within the namespace System.Runtime.Remoting.Messaging) makes a method automatically asynchronous, regardless of how the client calls it. Adding the method TakeAWhile() to your remote object class RemoteHello creates a fire-and-forget method. If the client calls it by the proxy, the proxy immediately returns to the client. On the server, the method finishes some time later:

```
[OneWay]
public void TakeAWhile(int ms)
{
    Console.WriteLine("TakeAWhile started");
    System.Threading.Thread.Sleep(ms);
    Console.WriteLine("TakeAWhile finished");
}
```

## SECURITY WITH .NET REMOTING

.NET Remoting has supported security since .NET 2.0. .NET Remoting offers confidentiality of the data that is transferred across the wire as well as authentication of the user.

Security can be configured with every channel. TCP, HTTP, and IPC channels support security configuration. With the server configuration you have to define the minimum security requirement of the communication, while the client configuration defines the capabilities regarding security. If the client defines a security configuration that is lower than the minimum requirements defined by the server, the communication fails.

Let’s start with the server configuration. The following extract of the configuration file shows how the security can be defined for the server.

With the XML attribute protectionLevel, you can specify whether the server requires encrypted data to be sent across the network. The possible values that can be set with the protectionLevel attribute are None, Sign, and EncryptAndSign. With the value Sign a signature is created that is used to verify whether the data that is sent didn’t change on its way across the network. However, it is still possible to read the data with a sniffer that reads all the data on the network. With the value EncryptAndSign, the data that is sent is also encrypted to make it impossible that systems not officially participating with the message transfer can read the data.

The attribute impersonate can be set to true or false. If impersonate is set to true, the server can impersonate the user of the client to access resources in its name:

```
<channels>
    <channel ref="tcp" port="9001"
        secure="true"
        protectionLevel="EncryptAndSign"
        impersonate="false" />
</channels>
```
