The key fact is that the DOM API is significantly slower than using `innerHTML`. If you go through the DOM to generate some user interface dynamically, you have to create every element, append each into the proper container, and then set properties. The alternative entails only that you define the HTML you want and render it into the page using `innerHTML`. The browser then does the rest by rendering your markup up into direct graphics.

Overall, DHTML and DOM manipulation are both useful depending on the context. There are many Web sites that discuss performance tests, and DHTML is always the winner. Anyway, DOM is still perfectly fast as long as you use it the right way—that is, create HTML fragments and append them to the proper container only as the final step.

# The XMLHttpRequest Object

Created by Microsoft and adopted soon thereafter by Mozilla, the `XMLHttpRequest` object is fully supported these days by the majority of Web browsers. The implementation can vary from one browser to the next, even though the top-level interface is nearly identical. For this reason, a W3C committee is at work with the goal of precisely documenting a minimum set of interoperable features based on existing implementations. An excellent presentation on the component can be found here: `http://developer.mozilla.org/en/docs/XMLHttpRequest`.

> **Note** When the `XMLHttpRequest` object was first released, the Component Object Model (COM) was ruling the world at Microsoft. The extensibility model of products and applications was based on COM and implemented through COM components. In the late 1990s, the right and natural choice was to implement this new component as a reusable automation COM object, named `Microsoft.XmlHttp`.
> 
> COM objects are external components that require explicit permission—safe for scripting—to run inside of a Web browser. The `XMLHttpRequest` object is certainly a safe component, but to enable it users need to decrease their security settings and accept any other component “declared” safe for scripting that is hanging around the Web sites they visit. The `XMLHttpRequest` object has finally become a browser object with Internet Explorer 7.0. All potential security concerns are therefore removed at the root.

Today, the `XMLHttpRequest` object is part of the browser object model and is exposed out of the `window` object. As a result, it can be instantiated through the classic `new` operator:

```
// The object name requires XML in capital letters
var proxy = new XMLHttpRequest();
```

When the browser is Internet Explorer (up to version 6.0), the `XMLHttpRequest` object must be instantiated using the `ActiveXObject` wrapper, as shown here:

```
var proxy = new ActiveXObject("Microsoft.XmlHttp");
```

Generally, Ajax frameworks (and JavaScript libraries with Ajax support, such as jQuery) check the current browser and then decide which route to take.