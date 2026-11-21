```
public string Get(int id)
{
    return "value";
}

//POST api/values.
[HttpPost]
public void Post([FromBody]string value)
{
}

//PUT api/values/5.
[HttpPut("{id}")]
public void Put(int id, [FromBody]string value)
{
}

//DELETE api/values/5.
[HttpDelete("{id}")]
public void Delete(int id)
{
}
}
}
```

The next step is to write code inside these stubbed-out methods to service requests for Customers and return the appropriate results. Just like an MVC application, these methods can be called by addressing a URL and passing parameters in the query string as part of the request. The response will be sent as the body of the HTTP response message (more on all this in a moment). Before writing these methods, it is important to note a little more about our HTTP services written with ASP.NET 5.0.

HTTP web services leverage the standard HTTP verbs of GET, PUT, POST, and DELETE. These HTTP verbs indicate the required HTTP actions. For example, if a user is requesting a page, the browser issues an HTTP GET to the server; if the user posts data to the page, the browser issues an HTTP POST. Services work the same way: the calling client issues an HTTP request (GET, POST, and so on). The request is mapped to your code via a route (more on this in a moment). Your code then returns the HTTP results as a response.

# Note

You can get by with just GET and POST for all your web service needs. In fact, there are many proponents of this approach. There was a time when not all browsers and corporate firewalls allowed PUT and DELETE. (All modern browsers do.) This chapter leverages all these HTTP verbs as Microsoft's template does the same. In fact, you can decorate a method as accepting both verbs (POST and DELETE, for example).

You use attributes to decorate methods in your controller with the appropriate HTTP verb. This allows ASP.NET to route the request appropriately. The following outlines these attributes and their usages: