```
using System.Web;

namespace Wrox.ProCSharp.ASPNETCore
{
public class SampleModule : IHttpModule
{
private const string allowedAddressesFile = "AllowedAddresses.txt";
private List<string> allowedAddresses;
public void Dispose()
{
}
public void Init(HttpApplication context)
{
context.LogRequest += new EventHandler(OnLogRequest);
context.BeginRequest += BeginRequest;
context.PreRequestHandlerExecute += PreRequestHandlerExecute;
}
private void BeginRequest(object sender, EventArgs e)
{
LoadAddresses((sender as HttpApplication).Context);
}
private void LoadAddresses(HttpContext context)
{
if (allowedAddresses == null)
{
string path = context.Server.MapPath(allowedAddressesFile);
allowedAddresses = File.ReadAllLines(path).ToList();
}
}
private void PreRequestHandlerExecute(object sender, EventArgs e)
{
HttpApplication app = sender as HttpApplication;
HttpRequest req = app.Context.Request;
if (!allowedAddresses.Contains(req.UserHostAddress))
{
throw new HttpException(403, "IP address denied");
}
}
public void OnLogRequest(Object source, EventArgs e)
{
// custom logging logic can go here
}
}
}
```

The file AllowedAddresses.txt contains a list of allowed IP addresses. In case you're using IPv6, you should also add an IPv6 address to allow communication between the client and the server, as shown here:

```
127.0.0.1
10.0.0.22
::1
```

The module is configured in the section system.webServer in the file Web.config. The configuration is similar to the handlers; only here it needs to be within modules:

```
<system.webServer>
<modules>
```