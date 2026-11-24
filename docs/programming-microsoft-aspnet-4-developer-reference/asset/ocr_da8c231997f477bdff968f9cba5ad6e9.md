> Important By default, AJAX-enabled WCF services run side by side with the ASP.NET application in the same AppDomain. Requests for an .svc resource are first dispatched to the ASP.NET runtime, but then the WCF hosting infrastructure intercepts these requests and routes them out of the HTTP pipeline. ASP.NET doesn’t participate in the processing of WCF requests past the PostAuthenticateRequest event in the request life cycle. At that point, in fact, the WCF infrastructure intercepts the request and starts processing that in total autonomy. In the default configuration, the WCF service method has no access to ASP.NET intrinsics, ASP.NET impersonation and URL authorization settings are ignored, and HTTP modules interested in filtering the WCF request past the PostAuthenticateRequest event never get a chance to do their work.

To support Ajax calls, you also need to expose service methods through HTTP requests and subsequently map methods to URLs. This is just what the WCF Web programming model has to offer. The WCF Web programming model enables services to support plain-old XML (POX) style messaging instead of SOAP, which is the key step to enabling the JSON calls that are typical of ASP.NET AJAX clients.

The following code snippet shows how to use the new WebGet attribute in the definition of a service contract:

```
[ServiceContract]
public interface ICalculator {
    [OperationContract]
    [WebGet]
    Long Add(Long x, Long y);
}

[OperationContract]
[WebGet(UriTemplate="Sub?p1={x}&p2={y}")]
Long Subtract(Long x, Long y);
}
```

The WebGet attribute qualifies a method as a retrieval operation and enables callers to use the HTTP GET verb to invoke it. The WebGet attribute also features the UriTemplate property. You use this property to specify which URL format is accepted to invoke the method. If not otherwise specified via an explicit UriTemplate property, the URI template for a WebGet method like the aforementioned Add is the following:

```
theService.svc/Add?x=1&y=2
```

The service name is followed by the method name, and formal parameters follow in order, each with its own actual value. You can change this standard URI template by changing the method name and formal parameter names.