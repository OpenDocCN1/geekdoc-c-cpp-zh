| PROPERTY NAME | EXAMPLE | DESCRIPTION |
|---|---|---|
| hostname | "www.wrox.com" | The name of the server without the port number. |
| href | "http://www.wrox.com" | The full URL of the currently loaded page. The toString() method of location returns this value. |
| pathname | "/WileyCDA/" | The directory and/or filename of the URL. |
| port | "8080" | The port of the request if specified in the URL. If a URL does not contain a port, then this property returns an empty string. |
| protocol | "http:" | The protocol used by the page. Typically "http:" or "https:". |
| search | "?q=javascript" | The query string of the URL. It returns a string beginning with a question mark. |

# Query String Arguments

Most of the information in location is easily accessible from these properties. The one part of the URL that isn’t provided in an easy-to-use query string. Though location.search returns everything from the question mark until the end of the URL, there is no immediate access to query-string arguments on a one-by-one basis. The following function parses the query string and returns an object with entries for each argument:

![](bbox=[0.05, 0.58, 0.1, 0.65])

```
function getQueryStringArgs(){
    //get query string without the initial ?
    var qs = (location.search.length > 0 ? location.search.substring(1) : ""),
    //object to hold data
    args = {},
    //get individual items
    items = qs.length ? qs.split("&") : [],
    item = null,
    name = null,
    value = null,
    //used in for loop
    i = 0,
    len = items.length;
    //assign each item onto the args object
    for(i=0; i < len; i++){
        item = items[i].split("=");
    }
}
```