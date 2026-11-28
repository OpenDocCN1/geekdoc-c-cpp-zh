```
public static HttpWebResponse SendWebRequest(string uri,
string parameters, string contentType, params Cookie[] cookies)
{
    var request = (HttpWebRequest) WebRequest.Create(uri);
    request.CookieContainer = new CookieContainer();
    if (cookies != null)
        cookies.ToList().ForEach(cookie =>
        request.CookieContainer.Add(cookie));

    request.AllowAutoRedirect = false;
    request.Method = "POST";
    request.ContentType = contentType;
    request.ContentLength = parameters.Length;

    using (var requestWriter = new StreamWriter(
        request.GetRequestStream(), System.Text.Encoding.ASCII))
    {
        requestWriter.Write(parameters);
    }

    return (HttpWebResponse) request.GetResponse();
}
```

On line 7, we convert the incoming parameters into a querystring that the web service will accept. We then specify that the content type of the request is application/x-www-form-urlencoded. This lets the service know this is a form request.

The call to the method SendWebRequest(string uri, string parameters, string contentType, params Cookie[] cookies) creates the HttpWebRequest. The new request is created via the WebRequest's static method Create(string uri). We also have built the method to accept a Cookie on line 21. This is so we can reuse this method for authenticated requests. Also, it can be used for both GET and POST requests. We've hard-coded it for POST on line 24 since all the requests we're sending will accept this.

To get the parameters into the request stream, we use a StreamWriter on the HttpWebRequest's GetRequestStream() on line 31. This example encodes the parameters to the ASCII format. Our method then returns an HttpWebResponse by calling the method GetResponse().

You'll need to launch your web browser and then run the test, which will now pass. Alternatively, if relaunching the site gets to be annoying, you can deploy the site to Internet Information Services (IIS) locally. This is covered in Section 12.2, Deploying Locally to IIS, on page 256.