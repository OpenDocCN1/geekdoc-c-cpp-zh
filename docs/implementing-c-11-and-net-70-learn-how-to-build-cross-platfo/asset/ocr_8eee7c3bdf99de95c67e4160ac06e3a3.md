```
services.AddSignalR(options =>
{
    options.DisableImplicitFromServicesParameters = true;
});
```

Now, we will overview the message serialization formats that SignalR supports.

# JSON versus MessagePack

By default, SignalR uses JSON to serialize messages when they get transferred between the client and the server. It also supports the MessagePack protocol. This protocol is similar to JSON, but it is binary. This means that the messages are not human-readable when they are serialized. But, at the same time, they are significantly smaller in size.

To enable MessagePack protocol on a SignalR server, you just need to download an additional NuGet package and apply some additional configuration. The name of the NuGet package you need to install is as follows:

```
Microsoft.AspNetCore.SignalR.Protocols.MessagePack
```

To enable MessagePack, you just need to call AddMessagePackProtocol() method while registering SignalR dependencies in the Program.cs file:

```
services.AddSignalR().AddMessagePackProtocol();
```

This concludes the overview of SignalR server configuration. Next, we will have a look at SignalR clients. We will start with an in-browser JavaScript client.

# JavaScript client for SignalR

To make a JavaScript client for SignalR work, we need to install a library for it. There are the following two primary ways of installing it:

+   1. Getting it from a content delivery network (CDN) or
+   2. Building one from the source.

Using CDN is the simplest way. There is already a JavaScript file available online. All you have to do is point at it. To do so, open the _Layout.cshtml file that is located in the Shared folder of the Pages folder. You will need to locate the script HTML element that references the site.js file and insert the following element before it:

```
<script src="https://cdnjs.cloudflare.com/ajax/libs/microsoft-signalr/6.0.1/signalr.min.js"></script>
```