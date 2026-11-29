# TABLE 13-1: Standard Endpoints in WCF 4.0

| STANDARD ENDPOINT | PURPOSE |
|---|---|
| announcementEndpoint | This endpoint has a fixed contract. It is only necessary to specify the binding and the address. |
| discoveryEndpoint | This endpoint is used to set up WCF discovery messages. |
| mexEndpoint | This endpoint is used to allow metadata exchange for your service. |
| workflowControlEndpoint | This endpoint is used to allow for the calling of control operations on a Windows Workflow Foundation instance. |
| webHttpEndpoint | This endpoint automatically adds a fixed webHttpBinding for the application with the webHttpBehavior. |
| webScriptEndpoint | This endpoint sets up a WCF service to allow calling from an Ajax-enabled web application. |
| udpAnnouncementEndpoint | This endpoint is used to send announcements over a User Datagram Protocol (UDP) binding. |
| udpDiscoveryEndpoint | This endpoint is used to send discovery messages over a UDP binding. |

You can use any of the endpoints shown in Table 13-1 by referencing them in the `<configuration>` element using the endpoint name. Following is an example:

```
<configuration>
<system.serviceModel>
<services>
<service name="WroxService">
<endpoint kind="basicHttpBinding" contract="*MyService"/>
<endpoint kinds="mexEndpoint" address="mex" />
</service>
</services>
</system.serviceModel>
</configuration>
```

# Discovery

There are two modes of operation:

+   Ad-hoc mode — In this mode, there is no centralized server, and all service announcements and client requests are sent in a multicast manner.

+   Managed mode — In this mode, you have a centralized server. Such a server is known as a discovery proxy, where the services are published centrally, and the clients who need to consume such published services connect to this to retrieve the necessary information.