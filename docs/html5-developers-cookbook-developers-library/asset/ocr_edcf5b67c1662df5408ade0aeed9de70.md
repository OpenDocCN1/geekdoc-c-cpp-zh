```
var val = (input.type == "text");
delete input;
return val;
}
if (inputSupport("date")) {
alert('The date input type is not supported');
//do something else instead
}
if (inputSupport("email")) {
alert('The email input type is not supported');
//do something else instead
}
});
```

If you have a small site, maybe with just a few new HTML5 elements that you want to make available in all browsers, then the previous approach may be suitable because it is a fairly quick fix. However, if you perform a lot of functional support detection, it is likely to become tedious, so you might consider using a JavaScript library such as Modernizr.

# INTERMEDIATE RECIPE:
Using Modernizr to Detect Features

Modernizr is a JavaScript library (found at http://modernizr.com) that detects what HTML5 and CSS3 features the browser supports and makes it simple for developers to test and code for the browsers that do not support some of the new technologies. In the previous examples, we used standard JavaScript to test for features, but with Modernizr it is incredibly easy.

Although Modernizr does the detection part for you, it does not, however, fill in the gaps and add the missing functionality for you. Regardless, it is an incredibly powerful bit of script that developers should be aware of and have ready in their arsenal. Now on version 2, the Modernizr library focuses on CSS3 detection, HTML5 tag support, and JavaScript API support. For each of these areas, the Modernizr library has particular properties that can be accessed after initialization and used to dynamically change the source and thus support multiple experiences and browsers. Some of the property flags include the following:

+   - Geolocation API
+   - localStorage
+   - sessionStorage
+   - Drag and Drop
+   - History Management
+   - applicationCache