response is a web page, but it can be just about any file. Or it can be an error message if the thing you requested no longer exists at that location. But the important thing is that you the user (a human being), and your user agent (the program you’re using to access the Internet) are on the client side of things. The server, which is just a computer, not a person, sends back its response, as illustrated in Figure 3-1.

![](bbox=[0.11, 0.19, 0.76, 0.33])

# Understanding the mysterious URL

The URL is a key part of the whole transaction, because that’s how the Internet finds the resource you’re seeking. On the Web, all resources use the Hypertext Transfer Protocol (HTTP), and thus their URLs start with http:// or https://. The difference is that http:// sends stuff across the wire in its raw form, which makes it susceptible to hackers and others who can “sniff out” the traffic. The https protocol is secure in that the data is encrypted, which means it’s been converted to a secret code that’s not so easy to read. Typically, any site with whom you do business and to whom you transmit sensitive information like passwords and credit card numbers, uses https to keep that information secret and secure.

The URL for any website can be relatively simple, such as Alan’s URL of https:// AlanSimpson.me. Or it can be complex to add more information to the request. Figure 3-2 shows parts of a URL, some of which you may have noticed in the past.

Note that the order matters. For example, it’s possible for a URL to contain a path to a specific folder or page (starting with a slash right after the domain name). The URL can also contain a query string, which is always last and always starts with a question mark (?). After the question mark comes one or more name=value pairs, basically the same syntax you’ve seen in data dictionaries and JSON. If there are multiple name=value pairs, they are separated by ampersands.

> TECHNICAL STUFF
> 
> A # followed by a name after the page name at the end of a URL is called a fragment, which indicates a particular place on the target page. Behind the scenes in the code of the page is usually a <a id="name"></a> tag that directs the browser to a spot on the page to which it should jump after it opens the page.