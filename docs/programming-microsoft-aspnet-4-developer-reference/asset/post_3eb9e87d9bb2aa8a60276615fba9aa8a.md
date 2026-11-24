
When you make a JSON request, you might need to send some data over to the remote server to guide the generation of the response. The second argument to getJSON represents the input you intend to pass. Here's an example:

```
var playerId = 1;
$.getJSON("yourServer/Player/Details", playerId, function(jsonData) {
    // Start using the information stored in the downloaded object here
    displayDetailsForPlayer(jsonData);
});
```

The getJSON function appends any input data to the URL as a query string. If the data is not of a primitive type, the function will convert it to a string before appending it to the URL. The request is placed as an HTTP GET request.

Any response is assumed to be JSON and is parsed as such using the global $.parseJSON function. The callback receives the parsed data ready to use.

## Getting HTML

A frequent action you might want to perform from a client page is downloading some HTML via a simple GET request. The load function is an instance (as opposed to global) function that you can call over a wrapped set. Here's the signature of the function:

```
$(selector).load(url, inputData, succeededCallback)
```

Note that input data and callback function are optional. In particular, the method is automatically bound to a default callback function that appends the downloaded markup to all elements in the wrapped set. Here's an example:

```
var templateType = 1;
$("#panelAdvancedOptions").load("/template.aspx", templateType);
```

If any callback is provided in the call, it is executed after the default callback. No call is ever attempted if the wrapped set is empty. If the input data is a JavaScript object, the request goes out as a POST instead of a GET.

You are not forced to download the entire content of the provided URL. If the URL contains a white space, anything that follows is interpreted as a jQuery selector. Look at the following example:

```
$("#panelAdvancedOptions").load("/template.aspx #area_1");
```

The entire URL content is downloaded, but jQuery then discards everything but the DOM tree selected by the #area_1 expression. When you use load, you should be aware that some tags might be discarded during the parsing process. This typically occurs with tags such as <html/> and <title/>, which are usually already part of the page.

## Cross-Domain Calls

The biggest difference between making a browser-led request and an Ajax-led request is in what happens after the response has been downloaded. The browser safely processes the response to display it. The script, on the other hand, can potentially make any use of the downloaded response—from building hopefully innocuous mashups to preparing cross-site scripting attacks. For this reason, all browsers implement the Same-Origin Policy (SOP), which means that script-led calls are allowed to hit only the same server that served the current page.

Nobody complained about SOP until Ajax became as popular as it is today. SOP represents a serious limitation for developers of Ajax applications because it prevents you from easily creating mashups and, more in general, to requesting data from a site that lives on a different host or that uses a different protocol. Workarounds have been in the works for years, but we're still looking for an official standard solution to the issue. W3C has a working draft for something called Cross-Origin Resource Sharing (CORS), which defines a common ground for browsers and Web servers to interoperate and enable applications to perform secure cross-site data transfers. Some browsers currently support CORS to some extent and through different APIs. That will probably be the mainstream approach in the near future.

While waiting for that, you might want to consider other approaches, such as using a server-side proxy, Silverlight or Flash applets and their workarounds to bypass SOP, and leveraging cross-domain enabled HTML tags such as `<script>` and `<iframe>`.

> **Note** When it comes to cross-domain calls, these are the options that work without requiring each user to tweak security settings on her browser. SOP is ultimately a browser policy, and each user can disable it by changing the browser's security settings.

## Cross-Domain HTML Tags

Both the `<script>` and `<iframe>` tags can be configured to download resources from any site, regardless of any origin policy that might be set. An `<iframe>` element can successfully download content from just about anywhere, but browsers apply restrictive policies as far as scripting that content is concerned. Cross-frame scripting is not allowed if content comes from different domains. So you're back at square one: how can you actually consume the downloaded content? In the end, the `<iframe>` trick proves helpful only when you need to upload data in a fire-and-forget manner to a cross-domain site.

With the `<script>` tag, instead, the downloaded content is restricted to JavaScript, but it can be freely consumed from within the caller page. With a bit of help from the remote server, you can download usable data from a different domain in the form of a JavaScript string and process it on the client. This requires using the JSON with Padding (JSONP) protocol. A JSONP solution is effective and cross-browser capable, but it can be used only with agreeable sites and in conformance with the rules they set.

## Basics of JSONP

A JSONP-enabled Web site is a Web site exposing a public endpoint that agrees to return a JSON string padded with a call to a caller-defined JavaScript function. For example, suppose that dino.com exposes an endpoint like this one:

```
http://www.dino.com/public/getcustomer/123
```

When invoked, the endpoint returns a JSON string that represents an object. If you try to call the URL just shown via Ajax, you likely will get an "access denied" error because of the SOP. If you use the same URL within a <script> tag, however, you successfully download the response of the method, except that you can't do much to further process it:

```
<script type="text/javascript" src="http://www.dino.com/public/getcustomer/123" />
```

A JSONP-enabled endpoint would rather wrap the JSON output string in a call to a JavaScript function that is defined locally within the context of the caller server. The JSONP output would look like this:

```
myHandler({ "Id" : "...", 'CompanyName' : "...", ... });
```

Because all browsers evaluate any content downloaded via a <script> immediately, JSONP does the trick of invoking some cross-domain code and processing the output locally. The myHandler function mentioned here is supposed to be a JavaScript function defined by the same developer who actually places the cross-domain Ajax call.

With JSONP, you find a way to instruct the remote server to return a string that wraps the JSON data into a call to your JavaScript function. A JSONP-enabled site is a site that offers you a programmatic and documented way to indicate which JavaScript function the response has to be wrapped in. Most JSON sites today allow this through an ad hoc parameter in the query string. For example, Flickr recognizes the jsoncallback parameter.

## JSONP in jQuery

Cross-domain calls can be successful only when you call a server that is JSONP enabled. If this condition is true, you can use many of the jQuery Ajax functions to set up a successful cross-domain call. For example, you can use the $.getJSON function, append the target JavaScript function name in the query string, and skip over the jQuery callback:

```
$.getScript("http://someserver/GetCustomer?js=myHandler", function () { })
```

Your JavaScript function will take care of processing the results of the query in JSON format. Although this approach is fully functional, it deviates a bit from the standard jQuery programming model in which the callback function defines the behavior to take at the end of the operation. For this reason, the $.getJSON function offers to generate a predefined but randomly named function to bypass browser policies. The predefined behavior of the autogenerated function will just invoke the callback, passing the JSON data. You trigger the generation of the random name using the following notation:

```
$.getJSON("http://someserver/GetCustomer?js=", function () {
// Place your code here that processes the response
... 
})
```

The query string parameter (js in the example) has to match the query string parameter that the server recognizes and supports. The ? placeholder instructs jQuery to generate a random and unique name. The following is a sample heading for a JSONP request that goes through jQuery:

```
GET /GetCustomer?js=jsonp1294078062559 HTTP/1.1
```

As a developer, you have no control over the algorithm that generates the JavaScript function name. Using a fixed name, however, brings you some benefits in terms of caching ability. If you use the $.ajax function to arrange a JSONP call, you can use the jsonp and jsonpCallback parameters to replace the query string parameter name and the JavaScript function name, respectively.

> Important. As mentioned, Microsoft provides full support for jQuery when it's used within ASP.NET applications. Microsoft also created a few components that were accepted as official jQuery plug-ins in late 2010. At least the biggest of them—the Templates plug-in—is incorporated in the main library with version 1.5. The Templates plug-in fills a significant gap in client-side programming because it provides a way to declare HTML-based, data-bound templates. Ajax calls make it easy to download fresh JSON data, but displaying raw data is never easy because you just want to display data in the context of a rich graphical layout. With templates, you have the power of HTML for the layout and an ad hoc syntax to control external data is inserted. Another interesting plug-in from Microsoft is the Data Link plug-in, which allows you to implement an MVVM-like design on the client. The plug-in keeps your user interface and data synchronized. It also makes it possible to keep the input fields of an HTML form in sync with the properties of a JavaScript object. Finally, the third Microsoft plug-in is the Globalization plug-in, which emits on the client information about more than 350 different cultures, thus enabling you to use formats or parse numbers, dates and times, calendars, and currencies according to the current settings.
