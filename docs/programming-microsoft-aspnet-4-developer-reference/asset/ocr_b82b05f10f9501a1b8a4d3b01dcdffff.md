# # The HttpCachePolicy Class

The HttpCachePolicy class is a programming interface alternative to using the @OutputCache directive. It provides direct methods to set cache-related HTTP headers, which you could also control to some extent by using the members of the HttpResponse object.

# ## Properties of the HttpCachePolicy Class

Table 18-10 shows the properties of the HttpCachePolicy class.

| Property | Description |
| :--- | :--- |
| VaryByHeaders | Gets an object of type HttpCacheVaryByHeaders, representing the list of all HTTP headers that will be used to vary cache output |
| VaryByParams | Gets an object of type HttpCacheVaryByParams, representing the list of parameters received by a GET or POST request that affects caching |

When a cached page has several vary-by headers or parameters, a separate version of the page is available for each HTTP header type or parameter name.

# ## Methods of the HttpCachePolicy Class

Table 18-11 shows the methods of the HttpCachePolicy class.

| Method | Description |
| :--- | :--- |
| AddValidationCallback | Registers a callback function to be used to validate the page output in the server cache before returning it. |
| AppendCacheExtension | Appends the specified text to the Cache-Control HTTP header. The existing text is not overwritten. |
| SetAllowResponseInBrowserHistory | When this setting is true, the response is available in the browser's History cache, regardless of the HttpCacheability option set on the server. |
| SetCacheability | Sets the Cache-Control HTTP header to any of the values taken from the HttpCacheability enumeration type. |
| SetETag | Sets the ETag header to the specified string. The ETag header is a unique identifier for a specific version of a document. |
| SetETagFromFileDependencies | Sets the ETag header to a string built by combining and then hashing the last modified date of all the files upon which the page is dependent. |
| SetExpires | Sets the Expires header to an absolute date and time. |
| SetLastModified | Sets the Last-Modified HTTP header to a particular date and time. |