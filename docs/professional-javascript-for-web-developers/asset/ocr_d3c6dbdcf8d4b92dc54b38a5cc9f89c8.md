```
khtml: 0,
opera: 0,

//specific version
ver: null
});

var browser = {
//browsers
ie: 0,
firefox: 0,
safari: 0,
konq: 0,
opera: 0,
chrome: 0,

//specific version
ver: null
};

//detection of rendering engines/platforms/devices here
return {
engine: engine,
browser: browser
};
} );
```

This code adds a private variable called `browser` that contains properties for each of the major browsers. As with the engine variable, these properties remain zero unless the browser is being used, in which case the floating-point version is stored in the property. Also, the `ver` property contains the full string version of the browser in case it's necessary. As you can see in the following example, the detection code for browsers is intermixed with the rendering-engine-detection code because of the tight coupling between most browsers and their rendering engines:

```
//detect rendering engines/browsers
var ua = navigator.userAgent;
if (window.opera) {
engine = browser.ver = window.opera.version();
engine.opera = browser.opera = parseFloat(engine.ver);
} else if (/AppleWebKit\/(\S+)/.test(ua)) {
engine.ver = RegExp["$1"];
engine.webkit = parseFloat(engine.ver);
}
//Figure out if it's Chrome or Safari
if (/Chrome\/(\S+)/.test(ua)) {
browser.ver = RegExp["$1"];
browser.chrome = parseFloat(browser.ver);
} else if (/Version\/(\S+)/.test(ua)) {
browser.ver = RegExp["$1"];
```