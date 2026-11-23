```
result = RequestAndResponseSamples.GetForm(context.Request);
break;
case "/writecookie":
    result = RequestAndResponseSamples.WriteCookie(context.Response);
    break;
case "/readcookie*":
    result = RequestAndResponseSamples.ReadCookie(context.Request);
    break;
case "/json":
    result = RequestAndResponseSamples.GetJson(context.Response);
    break;
default:
    result = RequestAndResponseSamples.GetRequestInformation(context.Request);
    break;
}
await context.Response.WriteAsync(result);
});
```

The following sections implement the different methods to show request headers, query strings, and more.

# Request Headers

Let's have a look at what information the client sends within the HTTP header. To access the HTTP header information, the HttpRequest object defines the Headers property. This is of type HeaderDictionary, and it contains a dictionary with the name of the header and a string array for the values. Using this information, the GetDiv method created earlier is used to write div elements for the client (code file WebSampleApp/RequestAndResponseSamples.cs):

```
public static string GetHeaderInformation(HttpRequest request)
{
    var sb = new StringBuilder();
    foreach (var header in request.Headers)
    {
        sb.Append(header.Key + string.Join("", " ", header.Value));
    }
    return sb.ToString();
}
```

The results you see depend on the browser you're using. Let's compare a few of them. The following is from Internet Explorer 11 on a Windows 10 touch device:

```
Connection: Keep-Alive
Accept: text/html,application/xhtml+xml,image/jxr,*, *
Accept-Encoding: gzip, deflate
Accept-Language: en-gb,en;q=0.5,de-AT;q=0.5,de;q=0.3
Host: localhost:32146
User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64; Trident/7.0; Touch; rv:11.0)
like Gecko
X-POWERED-BY:
Request-ID: f7d3899-4436-40a2-b736-111e8f43cbef
X-Original-Proto: http
X-Original-For: 127.0.0.1:8619
```

Google Chrome version 61.0 shows this information, including version numbers from AppleWebKit, Chrome, and Safari:

```
Connection: Keep-Alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,
Image/apng,*/*;q=0.8
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Host: localhost:32146
```