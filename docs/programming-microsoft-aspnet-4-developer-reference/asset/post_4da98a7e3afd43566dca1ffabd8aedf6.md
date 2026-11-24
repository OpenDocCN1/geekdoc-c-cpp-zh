
the content of a given attribute. The following code reads the value of the _maxlength_ attribute of a given text box:

```
var maxlength = $("#TextBox1").attr("maxlength");
```

To set it, instead, you just add a second parameter to _attr_, as shown here:

```
$("#TextBox1").attr("maxlength", 10);
```

You can use the function _attr_ to read and write any attributes. For the _value_ attribute, however, you can resort to the more specific _val_ function. The _val_ function has the same usage as the _attr_ function.

To get and set the inner text of an element, you use the _text_ function. The _html_ function is used to get and set the inner HTML of an element.

Sometimes you just want to make a copy of an element DOM element or subtree and duplicate it in various places around the page. The jQuery library offers the _clone_ function:

```
$(selector).clone();
```

Used in this way, the function performs a deep copy of matching elements, including attributes and descendants. The function, however, also supports an optional Boolean argument:

```
$(selector).clone(true);
```

If set to _true_ (_false_ is the default), the function performs a deep copy of matching elements, including attributes and descendants plus event handlers.

## The jQuery Cache

In client Web applications, data storage is an area of growing importance, and the work being done on it around the HTML 5 specification confirms this fact. Some browsers currently support forms of local storage even though the API is not unified yet. Local storage is persistent and is meant to replace certain use of cookies in the long run—for example, to store user-specific data. An in-memory cache is a different kind of thing, but it still has its own space.

## Cached Data and DOM Elements

The jQuery library offers simple but quite effective API to store data in the browser's memory for the duration of the session. Any data you park in the jQuery cache is lost once you close the browser window. The jQuery cache is centered on the _data_ function. This method allows you to associate some arbitrary data with all elements that match the selector.

Note that most of the time, though, you'll use selectors that match just a single DOM element. If multiple elements are selected, no data duplication will ever occur—only the reference is duplicated, not the data.

The jQuery cache is implemented as a plain dictionary where each element is characterized by name and a value. What about naming conventions to ensure uniqueness of entries? Binding data to DOM elements, in full respect of the jQuery philosophy, is also helpful because it makes it significantly simpler to name elements. Cached entries can have the same name as long as they are bound to different DOM elements.

## Working with Data in the In-Memory Cache

To add data to the cache, you select the DOM elements and then invoke the data function, passing the key and value.

```
$("#Grid1").data("DataSource", value)
```

The cache is fairly useful for storing data you download once and reuse frequently within the page. When you have a master/detail view and you get data for the detail view via Ajax, a call to the data function can save you roundtrips within the same session. Have a look at Figure 21-4.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_946_0.png)

FIGURE 21-4 An Ajax page that retrieves customer details from the server.

Every time the user selects a letter, the page downloads the list of all customers whose name begins with the letter. If the user clicks twice on, say, “A,” the list of customers is downloaded only once. Here’s the script code that manages the clicking:

```
// Attempt to grab data from the cache first
var data = loadFromCache(selection);
if (typeof(data) === "undefined") {
    FillViewInternal(data, true);
    return;
}

// Grab data from the server asynchronously
loadFromSource(selection);
```

Inside of the loadFromCache function, you simply build the key and place a call to the data function:

```
function loadFromCache(query) {
    var key = "Customers_" + query;
    var cachedInfo = $("#RootView").data(key);
    return cachedInfo;
}
```

Inside of the loadFromSource function, instead, you store downloaded data right into the cache object:

```
var key = "Customers_" + query;
$("#RootView").data(key, downloadedInfo);
```

Once it’s placed in the cache, the data never expires and must be removed manually to free up memory. To remove a piece of data from the cache, you use the removeData method:

```
$("#RootView").removeData(key);
```

## Ajax Capabilities

Ajax support in jQuery is centered on an abstraction of the browser’s XMLHttpRequest object and counts on a bunch of helper functions that address specific scenarios, such as getting a JSON response, getting a script file, or performing a cross-domain call.

## Plain Ajax Caller

In jQuery, to compose and control all aspects of your Web request, you use the ajax function, as shown next:

```
$.ajax({
    type: "POST",
    url: "getOrder.aspx",
    data: "id=1234&year=2010",
    success: function(response) {
        alert( response );
    }
});
```

The ajax function gets a list of parameters, such as type, url, data, dataType, cache, async, and success. The dataType parameter indicates the type of the expected response (for example, HTML, XML, JSON, JSONP, script). A few other parameters exist to let you further configure the HTTP request. You can refer to the jQuery online documentation for further details. The URL is http://api.jquery.com/jQuery.ajax.

The async parameter indicates whether the call has to go asynchronously or not. The cache Boolean parameter indicates whether you want the library to cache the response for future access to the same URL. Ajax calls are always cached by default except for when the data type is JSONP or script.

The $.ajax function supports several callbacks. The beforeSend callback is invoked just before sending the request out. The callback receives the settings of the call and represents your last chance to modify the call. The complete callback is invoked as soon as the response is received and regardless of the outcome. The callback receives a description of the HTTP status of the request and indicates whether the request completed successfully, resulted in an error, timed out, or pointed to a resource that was not modified. The callback won't receive the actual response, if there is any. Past the complete callback, the library fires either the success or error callback, depending on the context. The success callback receives the response sent over the wire by the server. The error callback gets a code for the type of error (timeout, parse, or error) and an exception object that provides, if possible, more details about the failure.

On top of the ajax function, a number of shortcut functions have been created that make it simpler for developers to place certain specific types of calls, such as calls for getting a script file or a JSON string. The get and post functions also exist to perform plain HTTP GET and POST requests.

## Global Ajax Event Handlers

The jQuery library provides a bunch of global handlers for Ajax events so that you can register your handlers that are invoked for each Ajax operation regardless of the code that triggers it. You can add handlers for the events in Table 21-8.

**TABLE 21-8 Global Ajax Events**

| Event | Description |
| :--- | :--- |
| ajaxComplete | Fires upon completion of any Ajax request, regardless of the outcome |
| ajaxError | Fires when an Ajax call fails |
| ajaxSend | Fires when an Ajax request is sent |
| ajaxStart | Fires when an Ajax request begins being processed |
| ajaxStop | Fires when no pending Ajax requests are left |
| ajaxSuccess | Fires when an Ajax request completes with success |

You can have multiple handlers for each of these events. If multiple handlers are registered, all of them are invoked in order.

## Getting Scripts

The getScript function requires you to provide the URL for the script file and an optional callback to execute upon downloading the script. Here's the signature of the function:

```
$.getScript(url, succeededCallback)
```

The interesting thing about the function is that the downloaded script is processed by jQuery right after downloading. This means that in the callback, you can already start using objects and features available in the script:

```
<script type="text/javascript">
$.getScript("mylib.js", function() {
  // Start using the features of the downloaded script here
});
</script>
```

The request being placed for the script is an HTTP GET. Keep in mind that if you need to tweak the request beyond the hardcoded settings of the getScript function, you better resort to the ajax function.

## Getting JSON

The getJSON function is ideal for invoking an HTTP endpoint that is expected to return a JSON-encoded string. Here's the signature of the function:

```
$.getJSON(url, inputData, succeededCallback)
```
