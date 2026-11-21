![](bbox=[0.123, 0.071, 0.873, 0.283])

# FIGURE 19.10 Two service methods in the same controller with the same HTTP verb and parameters will result in a server error (unless you change the route convention to include the action).

You can solve this problem by changing the route convention to include the action method. You do so by editing the `Route` attribute at the top of the class as follows: `[Route("api/[controller]/[action]")]`. This changes the convention to require the action name.

Notice that the route is now mapped to your method name. ASP.NET Web API also gives you control of your action names for the route. To change the action name (without renaming your methods), you add the `ActionName` attribute class. For example, you might use `[ActionName("Get")]` for the `GetCustomer` method and `[ActionName("GetOrder")]` for the `GetCustomerOrder` method. Doing so changes your URL route; now to get a customer, you would call `/api/customer/get/1`.

# Consuming an ASP.NET Web API Service

ASP.NET Web API services can be consumed by any client capable of speaking HTTP. This means other websites as well as native client applications. In the case of a website, you can use standard HTTP `GET` and `POST` messages to work with the service. Typically, you do so using JavaScript and the helper library, jQuery. This helper library simplifies sending requests and receiving response messages from services.

For native clients such as iOS, Android, and Windows, you use an HTTP framework class library. In Windows, this is the `System.Net.Http` namespace (or `Microsoft.Net.Http` inside the DNX Core 5.0) and the `HttpClient` class. This framework lets you easily make a request to an HTTP service and consume the results. This section discusses both using jQuery and `System.Net.Http` to access Web API services.