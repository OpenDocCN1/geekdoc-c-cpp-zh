# Which Browser?

The window object has a navigator property that returns a reference to the Navigator object. The Navigator object contains information about the browser being used. Its userAgent property will return information about the browser and operating system being used. For example, if I run the following line of code, it shows that I am using Safari version 10 on Mac OS:

```
window.navigator.userAgent
<< "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_3)
-> AppleWebKit/602.4.8 (KHTML, like Gecko) Version/10.0.3
-> Safari/602.4.8"
```

Don't rely on this information though, as it can be modified by a user to masquerade as a different browser. It can also be difficult to make any sense of the string returned, because all browsers pretend to be others to some degree. For example, every browser will include the string 'Mozilla' in its userAgent property, for reasons of legacy Netscape compatibility. The userAgent property has been deprecated from the official specification, but it remains well supported in all major browsers.

# Location, Location, Location

The window.location property is an object that contains information about the URL of the current page. It contains a number of properties that provide information about different fragments of the URL.

The href property returns the full URL as a string:

```
window.location.href
<< "https://www.sitepoint.com/premium/books/
javascript-novice-to-ninja"
```