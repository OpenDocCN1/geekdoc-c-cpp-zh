```
} else if (client.engine.gecko) {
    if (client.browser.firefox) {
    //do something for Firefox
    } else {
    //do something for other Gecko browsers
    }
}
```

# Identifying the Platform

In many cases, simply knowing the rendering engine is enough to get your code working. In some circumstances, however, the platform is of particular interest. Browsers that are available cross-platform (such as Safari, Firefox, and Opera) may have different issues on different platforms. The three major platforms are Windows, Mac, and Unix (including flavors of Linux). To allow for detection of these platforms, add a new object to client as follows:

```
var client = function(){
    var engine = {
    //rendering engines
    ie: 0,
    gecko: 0,
    webkit: 0,
    khtml: 0,
    opera: 0,
    //specific version
    ver: null
    }
    var browser = {
    //browsers
    ie: 0,
    firefox: 0,
    safari: 0,
    kong: 0,
    opera: 0,
    chrome: 0,
    //specific version
    ver: null
    }
    var system = {
    win: false,
    mac: false,
    x11: false
    }
    //detection of rendering engines/platforms/devices here
    return {
```