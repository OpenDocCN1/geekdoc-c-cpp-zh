You can use filters to rotate an element in older versions of Internet Explorer, but it's ugly and performs poorly:

```
.rotate {
transform: rotate(15deg);
filter: progid:DXImageTransform.Microsoft.Matrix(
sizingMethod='auto expand', M11=0.9659258262890683,
M12=-0.25881904510252074, M21=0.25881904510252074,
M22=0.9659258262890683);
-ms-filter: "progid:DXImageTransform.Microsoft.Matrix(
M11=0.9659258262890683, M12=-0.25881904510252074,
M21=0.25881904510252074, M22=0.9659258262890683,
sizingMethod='auto expand' ");
zoom: 1;
}
```

This filter's syntax isn't worth going into here. If you want to rotate an element in Internet Explorer, go to http://www.useragentman.com/IETransformsTranslator/ for cross-browser code for a given transform. Just edit the original transform expression; the older IE version will be updated accordingly. This page provides transform declarations that are outdated, but the IE filter is accurate.

# Transitions

Animation has certainly been possible for some time with JavaScript, but native CSS transitions generally require less client-side processing, so they'll usually appear smoother. On mobile devices with limited computing power, this can be a lifesaver.

As much fun as it's been to have a feature work in IE9, it's time to again leave that browser behind. IE10 and all other browsers support CSS transitions, and transitions are UI enhancements, and fail accessibly, so we need not worry about archaic IE browsers.

Transitions allow the values of CSS properties to change over time, essentially providing simple animations. For example, if a link changes color on hover, you can have it gradually fade from one color to the other instead of a sudden change. They're both transitions, but with the CSS transition property the color transition can be gradual. If the browser lacks support for transitions, the change will be immediate instead of gradual, which is fine and accessible.