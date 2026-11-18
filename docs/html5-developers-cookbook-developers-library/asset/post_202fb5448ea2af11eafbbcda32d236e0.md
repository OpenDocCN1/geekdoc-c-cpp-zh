
- Canvas
- Web Sockets
- Web Workers
- Web SQL Database
- Input Types
- Input Attributes

The Modernizr library, or in its terms *micro-library*, is simple to use and has been integrated into major and minor sites around the world. Until all browsers support all features uniformly of HTML5, CSS3, and the JavaScript APIs, there will be a need for tools such as Modernizr.

So, how do you use it? To generate your file, you have to select the features you want to test for. Selecting only a few features is useful because it keeps the file size down and it makes you think more specifically about the features your website will have. So first, you generate a file from the site and, as shown in Listing 3.7, include the link in the head tag and add a class of `no-js` to the `html` tag.

## Listing 3.7 Setting Up with Modernizr

```
<!DOCTYPE html>
<html class="no-js" lang="en">
<head>
<meta charset="utf-8">
<title>Let's go Modernizr</title>
<script src="modernizr.js"></script>
</head>
<body>
</body>
</html>
```

The Modernizr script will run automatically when included and will replace the `no-js` class attribute added to the `html` element. The script will dynamically attach CSS classes of what functionality the browser supports and also what functionality the browser *does not* support. The following code shows the `html` tag after the Modernizr script has run and replaced the `class` attribute in Chrome version 8. As you can see, the Chrome 8 browser supports many CSS3 and HTML5 goodies but does not support, for example, WebGL, so it adds a class of `no-webgl`.

```
<html lang="en" class=" js flexbox canvas canvastext no-webgl no-touch geolocation postmessage websqldatabase no-indexeddb hashchange history draganddrop websockets rgba hsla multiplebgs backgroundsize borderradius borderimage boxshadow textshadow opacity cssanimations csscolumns cssgradients cssreflections csstransforms no-csstransforms3d csstransitions fontface video audio localstorage sessionstorage webworkers applicationcache svg inlinesvg smil svgclippaths">
```

Listing 3.8 shows a simple use of how Modernizr exposes different feature support in the CSS tags by checking for Session Storage API support. If session storage is available, then the .sessionstorage class style will be used, and if session storage is not supported, then the .no-sessionstorage class style will be used.

## Listing 3.8 CSS Options with Modernizr

```
<!DOCTYPE html>
<html class="no-js" lang="en">
<head>
    <meta charset="UTF-8" />
    <title>Modernizr CSS</title>
    <style>
    div.storageNo, div.storageYes { display: none; }
    .no-sessionstorage div.storageNo { display: block; }
    .sessionstorage div.storageYes { display: block; }
    </style>
    <script src="modernizr.js" type="text/javascript"></script>
</head>
<body>
    <div class="storageNo">SessionStorage is not supported.</div>
    <div class="storageYes">SessionStorage is supported.</div>
</body>
</html>
```

So, in the previous example, the corresponding div will be displayed based on the support. But you could use this for any of the JavaScript API usage. A listing of all the properties exposed on the Modernizr object is available on the http://modernizr.com website in the documentation section.

Although this is useful for CSS development, Modernizr has a wealth of JavaScript properties that can be used for feature detection. In Listing 3.9, you programmatically alert the user whether session storage is available depending on a property of the Modernizr object.

## Listing 3.9 Feature Detection with Modernizr and JavaScript

```
<!DOCTYPE html>
<html class="no-js">
<head>
    <meta charset="UTF-8" />
    <title>Modernizr JS</title>
    <script src="modernizr.js" type="text/javascript"></script>
</script>
if (Modernizr.sessionstorage) {
    alert('SessionStorage is supported.');
} else {
    alert('SessionStorage is not supported.');
}
</script>
</head>
<body>
</body>
</html>
```

You can also use Modernizr in conjunction with jQuery and other libraries. Listing 3.5 uses a JavaScript solution to provide a calendar widget to browsers that do not support the HTML5 date input type. In Listing 3.10, we have re-created this example using Modernizr as our detection tool.

## Listing 3.10 jQuery Calendar Fallback with Modernizr

```
<!DOCTYPE html>
<html class="no-js" lang="en">
<head>
<meta charset="utf-8">
<title>let's go Modernizr</title>
<script src="modernizr2.js"></script>
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.4.4/jquery.min.js"></script>
<script src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8.7/jquery-ui.min.js"></script>
<link rel="stylesheet"
href="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8.7/themes/base/jquery-ui.css" media="screen" />
<script>
$(function(){
//check to see browser does not support input type
if ("Modernizr.inputtypes.date") {
$("input[type='date']").datepicker({
dateFormat: 'yy-mm-dd' // same format as in the HTML5 specification
});
}
});
</script>
</head>
<body>
<form>
<label for="date">What date do you leave?</label>
<input required type="date" id="date" name="date" />
<input type="submit" value="Submit" />
</form>
</body>
</html>
```

You do not typically have to use the opening bit of the JavaScript $(function() {}) as we did in Listing 3.10, but in this example we are using a jQuery calendar so it is needed. And that is all there is to it. It is really easy, and there are dozens of options in the Modernizr documentation at http://modernizr.com/docs, including the flexibility to extend the library with new tests.

## Polyfilling

Being able to detect what HTML5 features are supported, either with your own code or using Modernizr, is only half the battle. Ultimately the goal is to be able to support the HTML5 functionality in the various browsers and versions of browsers that your users use to visit the web applications and sites you create. To allow for browsers that do not support a specific HTML5 functionality, you would need to use a third-party library that includes code for the various browsers to have the same functionality. The code or library of code that allows the feature to be supported on browsers is called a polyfill or polyfiller. An example of a polyfiller could be a library that provides canvas support for Internet Explorer since Internet Explorer does not support the canvas element directly but has its own drawing functionality such as Silverlight. You want to be able to develop with the new APIs and still offer the same experience to browsers that do not support them natively. We have seen examples of using a JavaScript library such as jQuery to plug some of the gaps, but there is no one library that will fix everything.

It is not just the older browsers that have holes in HTML5 features; new browsers do not universally cover HTML5 yet either. So, either with your own detection code or by using Modernizr, you will need to load an appropriate polyfill library to provide the same level of support for HTML5 features across multiple browsers. In fact, Modernizr provides a utility for loading scripts directly through its Modernizr.load method, which is based on a test for a specific feature, and the results can dynamically load a polyfill, which you provide as shown here:

```
Modernizr.load({
    test: Modernizr.canvas,
    yep: "myCanvas.js",
    nope: "myCanvasPolyfiller.js"
});
```

> **Tip**
> 
> The Modernizr.load method is actually an aliased command to an included third-party JavaScript library titled yepnope.js, which you can find at http://yepnopejs.com. The library is dedicated to being a fast conditional resource loader with a small footprint. The library can be used separately or via the Modernizr load alias method. The yepnope JavaScript library is beneficially for conditionally loading either CSS or JavaScript through the testing of various types of data objects from strings to arrays.

There is a wide array of polyfills already developed for multiple components in various browsers; you can find a broad list at http://github.com/Modernizr/Modernizr/
