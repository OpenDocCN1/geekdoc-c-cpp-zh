
> Each plugin object is also an array of MimeType objects that can be accessed using bracket notation. Each MimeType object has four properties: description, which is a description of the MIME type; enabledPlugin, which is a pointer back to the plugin object; suffixes, which is a comma-delimited string of file extensions for the MIME type; and type, which is the full MIME type string.

Detecting plug-ins in Internet Explorer is more problematic, because it doesn't support Netscape-style plug-ins. The only way to detect plug-ins in Internet Explorer is to use the proprietary ActiveXObject type and attempt to instantiate a particular plug-in. Plug-ins are implemented in Internet Explorer using COM objects, which are identified by unique strings. So to check for a particular plug-in, you must know its COM identifier. For instance, the identifier for Flash is *ShockwaveFlash.ShockwaveFlash*. With this information, you can write a function to determine if the plug-in is installed in Internet Explorer as follows:

```javascript
//plugin detection for Internet Explorer
function hasIEPlugin(name) {
    try {
        new ActiveXObject(name);
        return true;
    } catch (ex) {
        return false;
    }
}

//detect flash
alert(hasIEPlugin("ShockwaveFlash.ShockwaveFlash"));

//detect quicktime
alert(hasIEPlugin("QuickTime.QuickTime"));
```

PluginDetectionExample02.htm

In this example, the hasIEPlugin() function accepts a COM identifier as its sole argument. In the function, an attempt is made to create a new ActiveXObject instance. This is encapsulated in a try-catch statement because an attempt to create an unknown COM object will throw an error. Therefore, if the attempt is successful, the function returns true. If there is an error, the catch block gets executed, which returns false. This code then checks to see if the Flash and QuickTime plug-ins are available in Internet Explorer.

Since these two plug-in-detection methods are so different, it's typical to create functions that test for specific plug-ins rather than use the generic methods described previously. Consider this example:

```javascript
//detect flash for all browsers
function hasFlash() {
    var result = hasPlugin("Flash");
    if (!result) {
        result = hasIEPlugin("ShockwaveFlash.ShockwaveFlash");
    }
    return result;
}

//detect quicktime for all browsers
function hasQuickTime(){
    var result = hasPlugin("QuickTime");
    if (result){
        result = hasIEPlugin("QuickTime.QuickTime");
    }
    return result;
}

//detect flash
alert(hasFlash());

//detect quicktime
alert(hasQuickTime());
```

PluginDetectionExample03.htm

This code defines two functions: hasFlash() and hasQuickTime(). Each function attempts to use the non-Internet Explorer plug-in-detection code first. If that method returns false (which it will for Internet Explorer), the Internet Explorer plug-in-detection method is called. If the Internet Explorer plug-in-detection method also returns false, then the result of the overall method is false. If either plug-in-detection function returns true, then the overall method returns true.

> The plugins collection has a method called refresh(), which refreshes plugins to reflect any newly installed plug-ins. This method accepts a single argument: a Boolean value indicating if the page should be reloaded. When set to true, all pages containing plug-ins are reloaded; otherwise the plugins collection is updated, but the page is not reloaded.

## Registering Handlers

Firefox 2 introduced the registerContentHandler() and registerProtocolHandler() methods to the navigator object. (These are now formally defined in HTML 5.) These methods allow a Website to indicate that it can handle specific types of information. With the rise of online RSS readers and online e-mail applications, this is a way for those applications to be used by default just as desktop applications are used.

The registerContentHandler() method accepts three arguments: the MIME type to handle, the URL of the page that can handle that MIME type, and the name of the application. For instance, to register a site as a handler of RSS feeds, you can use the following code:

```javascript
navigator.registerContentHandler("application/rss+xml",
"http://www.somereader.com/feed?s=", "Some Reader");
```

The first argument is the MIME type for RSS feeds. The second argument is the URL that should receive the RSS-feed URL. In this second argument, the %s represents the URL of the RSS feed, which the browser inserts automatically. The next time a request is made for an RSS feed, the browser will navigate to the URL specified and the web application can handle the request in the appropriate way.

> Firefox through version 4 allows only three MIME types to be used in registerContentHandler(): "application/rss+xml", "application/atom+xml", and "application/vnd.mozilla.maybe.feed". All three do the same thing: register a handler for all RSS and Atom feeds.

A similar call can be made for protocols by using registerProtocolHandler(), which also accepts three arguments: the protocol to handle (i.e., "mailto" or "ftp"), the URL of the page that handles the protocol, and the name of the application. For example, to register a web application as the default mail client, you can use the following:

```javascript
navigator.registerProtocolHandler("mailto",
"http://www.somemailclient.com?cmd=%s", "Some Mail Client");
```

In this example, a handler is registered for the mailto protocol, which will now point to a web-based e-mail client. Once again, the second argument is the URL that should handle the request, and %s represents the original request.

> In Firefox 2, registerProtocolHandler() was implemented but does not work. Firefox 3 fully implemented this method.

## THE SCREEN OBJECT

The screen object (also a property of window) is one of the few JavaScript objects that have little to no programmatic use; it is used purely as an indication of client capabilities. This object provides information about the client's display outside the browser window, including information such as pixel width and height. Each browser provides different properties on the screen object. The following table indicates the properties and which browsers support them.

| PROPERTY | DESCRIPTION | IE | FIREFOX | SAFARI/CHROME | OPERA |
|---|---|---|---|---|---|
| availHeight | The pixel height of the screen minus system elements such as Windows (read only). | X | X | X | X |
| availLeft | The first pixel from the left that is not taken up by system elements (read only). | | X | X | |
| availTop | The first pixel from the top that is not taken up by system elements (read only). | | X | X | |
| availWidth | The pixel width of the screen minus system elements (read only). | X | X | X | X |
| bufferDepth | Reads or writes the number of bits used for offscreen bitmap rendering. | X | | | |
| colorDepth | The number of bits used to represent colors; for most systems, 32 (read only). | X | X | X | X |
| deviceXDPI | The actual horizontal DPI of the screen (read only). | X | | | |
| deviceYDPI | The actual vertical DPI of the screen (read only). | X | | | |
| fontSmoothingEnabled | Indicates if font smoothing is turned on (read only). | X | | | |
| height | The pixel height of the screen. | X | X | X | X |
| left | The pixel distance of the current screen's left side. | | X | | |
| logicalXDPI | The logical horizontal DPI of the screen (read only). | X | | | |
| logicalYDPI | The logical vertical DPI of the screen (read only). | X | | | |
| pixelDepth | The bit depth of the screen (read only). | | X | X | X |
| top | The pixel distance of the current screen's top. | | X | | |
| updateInterval | Reads or writes the update interval for the screen in milliseconds. | X | | | |
| width | The pixel width of the screen. | X | X | X | X |

This information is often aggregated by site-tracking tools that measure client capabilities, but typically it is not used to affect functionality. This information is sometimes used to resize the browser to take up the available space in the screen as follows:

```javascript
window.resizeTo(screen.availWidth, screen.availHeight);
```

As noted previously, many browsers turn off the capability to resize the browser window, so this code may not work in all circumstances.

Mobile devices behave a little differently with respect to screen dimensions. A device running iOS will always return dimensions as if the device is being held in portrait mode (1024 x 768). Android devices, on the other hand, properly adjust the values of screen.width and screen.height.

## THE HISTORY OBJECT

The history object represents the user's navigation history since the given window was first used. Because history is a property of window, each browser window, tab, and frame has its own history object relating specifically to that window object. For security reasons, it's not possible to determine the URLs that the user has visited. It is possible, however, to navigate backwards and forwards through the list of places the user has been without knowing the exact URL.

The go() method navigates through the user's history in either direction, backward or forward. This method accepts a single argument, which is an integer representing the number of pages to go backward or forward. A negative number moves backward in history (similar to clicking the browser's Back button), and a positive number moves forward (similar to clicking the browser's Forward button). Here's an example:

```javascript
//go back one page
history.go(-1);

//go forward one page
history.go(1);

//go forward two pages
history.go(2);
```

The go() method argument can also be a string, in which case the browser navigates to the first location in history that contains the given string. The closest location may be either backward or forward. If there's no entry in history matching the string, then the method does nothing, as in this example:

```javascript
//go to nearest wrox.com page
history.go("wrox.com");

//go to nearest nczonline.net page
history.go("nczonline.net");
```
