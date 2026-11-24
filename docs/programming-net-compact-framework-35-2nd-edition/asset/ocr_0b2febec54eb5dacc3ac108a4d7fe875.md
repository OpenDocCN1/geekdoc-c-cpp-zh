becomes

```
binding="basicHttpBinding"
```

Once we do so, we have a valid App.Config file.
We also have completed the Data Synchronization Service. We can now turn our attention to our Smart Device client project.

# 8.6.2.3 Completing the Client

When we changed the binding specification of our service to basicHttpBinding, it became a conventional Web service, something that .NET Compact Framework applications have been communicating with for some time now. And almost always, we enable that communication in our Smart Device application by adding a Web reference to the Web service. To add a Web reference, the service must be running, so we go to our service project and run it.

> **NOTE**
> 
> It is important that your client program not be running at this time. If it is, you will be unable to add a Web reference to your client project. If you are still developing both projects within the same solution, running the service will cause the client to be deployed. If that happens, you will need to cancel that deployment.

Once the service is up and running, a default client program is automatically started, a portion of which is shown in Figure 8.23.
We are interested in the URL displayed on the second line in the window. It should be exactly what we specified in the baseAddress element of the App.Config file, suffixed with “mex” (which indicates the location for metadata exchange and which you need to ignore when setting the reference). As

![](bbox=[0.38, 0.77, 0.62, 0.89])

FIGURE 8.23. The Test Client Program Displayed