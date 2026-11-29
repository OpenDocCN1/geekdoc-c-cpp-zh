+   - per_page—The maximum number of results to return (up to 500). If this parameter is omitted, the default is 100.
+   - privacy_filter—1 indicates only publicly accessible photos should be returned.

Line 65 calls class HttpClient's GetStringAsync method, which uses the URL specified as the string argument to request information from a web server. Because this URL represents a call to a web-service method, calling GetStringAsync will invoke the Flickr web service to perform the request. GetStringAsync returns a Task<string> representing a promise to eventually return a string containing the search results. Line 68 then awaits the Task's result. At this point, if the Task is complete, method searchButton_Click's execution continues at line 71; otherwise, program control returns to method searchButton_Click's caller until the results are received. This allows the GUI thread of execution to handle other events, so the GUI remains responsive while the search is ongoing. Thus, you could decide to start a different search at any time (which cancels the original search in this app).

# ## 23.6.3 Processing the XML Response

When the Task completes, program control continues in method searchButton_Click at line 68 where the app begins processing the XML returned by the web service. A sample of the XML is shown in Fig. 23.5.

```
1 <rsp stat="ok">
2 <photos page="1" pages="1" perpage="500" total="5">
3 <photo id="4706145820" owner="88326688@N04" secret="404abab966"
4 server="8130" farm="9" title="fuchsiaflowers" ispublic="1"
5 isfriend="0" isfamily="0"/>
6 <photo id="8707026559" owner="88326688@N04" secret="97be93bb05"
7 server="8115" farm="9" title="redflowers" ispublic="1"
8 isfriend="0" isfamily="0"/>
9 <photo id="8707023603" owner="88326688@N04" secret="544d0533ef"
10 server="8263" farm="9" title="yellowflowers" ispublic="1"
11 isfriend="0" isfamily="0"/>
12 </photos>
13 </rsp>
```

# Fig. 23.5 | Sample XML response from the Flickr APIs.

# ## XML Elements and Attributes

XML represents data as elements, attributes and text. XML delimits elements with start tags and end tags. A start tag consists of the element name, possibly followed by attribute-Name=value pairs, all enclosed in angle brackets. For example, line 1 in the sample XML

```
<rsp stat="ok">
```

is the start tag for an rsp element containing the entire web-service response. This tag also contains the attribute stat (for "status")—the value "ok" indicates that the Flickr web-service request was successful. An end tag consists of the element name preceded by a forward slash (/) in angle brackets (for example, </rsp> in line 19, which denotes "end of response").