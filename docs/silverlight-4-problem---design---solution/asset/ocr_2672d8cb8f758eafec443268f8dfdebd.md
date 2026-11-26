```
LISTING 2-13: ServiceReferences.ClientConfig (located in the ASMXWebServiceCall project)
<configuration>
    <system.serviceModel>
        <bindings>
            <basicHttpBinding>
                <binding name="*ExerciseServiceSoap*" maxBufferSize="*2147483647*"
                    maxReceivedMessageSize="*2147483647*">
                    <security mode="None" />
                </binding>
            </basicHttpBinding>
        </bindings>
        <client>
            <endpoint address="http://localhost:1038/Services/ExerciseService.asmx*"
                bindings="basicHttpBinding" bindingConfiguration="*ExerciseServiceSoap*"
                contract="*ExerciseService.ExerciseServiceSoap*" name="*ExerciseServiceSoap*" />
        </client>
    </system.serviceModel>
</configuration>
```

# WCF Services

In addition to the traditional ASMX SOAP-based web services, Silverlight can also consume WCF services. Consuming a WCF service in a Silverlight application involves many of the same techniques described previously. Once you have installed the Silverlight developer tools, Visual Studio will have made available a new service template that you can use to create WCF services that are ready to be used with Silverlight. The new template is called the “Silverlight-enabled WCF service.” What this template does is ensure that the service is created with the AspNetCompatibilityRequirements attribute set to Allowed. This attribute enables ASP.NET compatibility mode. Without this option enabled the WCF service will not have access to the HTTP pipeline. This means that your service will not have access to the HttpContext object, session state, or any of the other ASP.NET features that are made available to traditional ASMX web services. In most cases, you will want to have access to these objects from your services, especially the session state. This compatibility mode is also required if you want to enable access to the ASP.NET authentication, authorization, or profile services from Silverlight. In the FitnessTrackerPlus application, you will need to have access to all of these items from your services so if you were to choose WCF as your solution for the business logic layer, then this project template is the best way to create those services. Listing 2-14 shows the WCF version of the ExerciseService that was created in the previous example:

```
LISTING 2-14: ExerciseService.svc.cs (located in the WCFServiceCall project)
using System;
using System.ServiceModel;
using System.ServiceModel.Activation;
using System.Collections.Generic;

namespace WCFServiceCall.Web.Services
```