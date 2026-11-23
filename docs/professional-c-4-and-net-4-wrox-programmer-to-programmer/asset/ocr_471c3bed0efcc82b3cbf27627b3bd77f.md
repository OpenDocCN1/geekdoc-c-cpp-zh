```
{
    public SimpleComponent()
    {
    }
}
```

code snippet SimpleServer/SimpleComponent.cs

The method Welcome() returns only "Hello, " with the name that is passed to the argument. So that you can see some visible result in the Component Services Explorer while the component is running, Thread.Sleep() simulates some processing time:

```
public string Welcome(string name)
{
    // simulate some processing time
    System.Threading.Thread.Sleep(1000);
    return "Hello, " + name;
}
```

Other than applying some attributes and deriving the class from ServicedComponent, there's nothing special to do with classes that should use Enterprises Services features. All that is left to do is build and deploy a client application.

In the first sample component, the attribute [EventTrackingEnabled] was set. Some more commonly used attributes that influence the configuration of serviced components are described in the following table.

| ATTRIBUTE CLASS | DESCRIPTION |
|---|---|
| EventTrackingEnabled | Setting the attribute EventTrackingEnabled allows monitoring the component with the Component Services Explorer. Setting this attribute to true has some additional overhead associated; that's why, by default, event tracing is turned off. |
| JustInTimeActivation | With this attribute, the component can be configured to not activate when the caller instantiates the class, but instead when the first method is invoked. Also, with this attribute the component can deactivate itself. |
| ObjectPooling | If the initialization time of a component is long compared to the time of a method call, an object pool can be configured with the attribute ObjectPooling. With this attribute, minimum and maximum values can be defined that influence the number of objects in the pool. |
| Transaction | The attribute Transaction defines transactional characteristics of the component. Here, the component defines whether a transaction is required, supported, or not supported. |

# DEPLOYMENT

Assemblies with serviced components must be configured with COM+. This configuration can be done automatically or by registering the assembly manually.

# Automatic Deployment

If a .NET client application that uses the serviced component is started, the COM+ application is configured automatically. This is true for all classes that are derived from the class ServicedComponent. Application and class attributes such as EventTrackingEnabled define the characteristics of the configuration.

Automatic deployment has an important drawback. For automatic deployment to work, the client application needs administrative rights. If the client application that invokes the serviced component is ASP.NET, the ASP.NET runtime usually doesn't have administrative rights. With this drawback, automatic deployment is useful only during development time. However, during development, automatic deployment is an extremely advantageous feature because it is not necessary to do manual deployment after every build.