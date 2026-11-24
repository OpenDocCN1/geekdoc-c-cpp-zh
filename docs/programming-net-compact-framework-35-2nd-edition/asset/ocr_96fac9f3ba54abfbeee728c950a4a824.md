# 10.3.3 Instantiating a WCF Client

As we discussed earlier in this chapter, you need three things to access a WCF endpoint: an address, a binding, and a contract. If you want, you can create each of these items yourself in your WCF client. In other words, you can take control of individual elements and modify them as needed. For example, a WCF client might know several different addresses for a service and may decide which one to use based on time of day or geographical location (one for Asia, another for Europe, and a third for the United States). Or there might be different security configurations—different certificates, for example—that you need to dynamically alter.

In addition to enabling greater flexibility in configuration, there is one situation when you are required to use the more verbose approach. That occurs for client proxy code that is generated from a local service DLL (the second method described in the preceding section). Here is code that creates each required element of a WCF endpoint—address, binding, and contract—in connecting to the WCF service:

```
var address = new EndpointAddress(
    "http://10.0.8.10:8731/SmartMeter/Provider");
var binding = new BasicHttpBinding();
var Provider = new ProviderClient(binding, address);

var addrUsage = new EndpointAddress(
    "http://10.0.8.10:8731/SmartMeter/Usage");
var bindUsage = new BasicHttpBinding();
var ClientUsage = new UsageClient(bindUsage, addrUsage);
```

The auto-generated proxy code supports your doing that. It also supports your creating a connection with a single line of code. That code involves creating an instance of a class that starts with the service name and ends with the word Client. The Provider proxy provides a class named ProviderClient; the Usage proxy provides a class named UsageClient. In these two lines of code, we create an instance of each:

```
var pc = new ProviderClient();
var uc = new UsageClient();
```

When you develop desktop WCF clients, the proxy classes contain a Close method. This is not the case on the proxies that are created for Windows Mobile clients. (You get a reminder about the need to call the Close method when you enter the service URL into a browser.) Since your proxies