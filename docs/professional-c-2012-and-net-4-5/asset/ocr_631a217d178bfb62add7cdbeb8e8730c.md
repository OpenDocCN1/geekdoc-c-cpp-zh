![](bbox=[0.146, 0.086, 0.773, 0.233])

# FIGURE 43-10

Routing can also be used to change the communication protocol (see Figure 43-11). The client can use the HTTP protocol to call a request and sends this to the router. The router acts as a client with the net.tcp protocol and calls a service forwarding the message.

![](bbox=[0.146, 0.353, 0.773, 0.413])

# FIGURE 43-11

Using routing for scalability is another scenario (see Figure 43-12). Depending on a field of the message header or also information from the message content, the router can decide to forward a request to one or the other server. Requests from customers that start with the letter A–F go to the first server, G–N to the second one, and O–Z to the third.

![](bbox=[0.146, 0.533, 0.773, 0.693])

# FIGURE 43-12

# Sample Application

With the routing sample application, a simple service contract is defined where the caller can invoke the GetData operation from the IDemoService interface (code file RoutingSample/DemoService/IDemoService.cs):

```
using System.ServiceModel;

namespace Wrox.ProCSharp.NCF
{
    [ServiceContract(Namespace="http://www.cninnovation.com/Services/2012'")]
    public interface IDemoService
    {
        [OperationContract]
        string GetData(string value);
    }
}
```