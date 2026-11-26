**NOTE**
Prototype is free, open-source software. You can download it from its official website at http://www.prototypejs.org/. Prototype is also built into the Ruby on Rails framework for server-side language Ruby—see http://www.rubyonrails.com/ for more information.

**NOTE**
jQuery's home page is at http://jquery.com/, where you can not only download the latest version, but also gain access to extensive documentation and example code. The companion UI library can be found at http://jqueryui.com/.

**TIP**
If you don't want to download and store the jQuery library on your own computer, you can use a remotely hosted version, such as the one by Google. Instead of including a locally hosted js file in your page head, use the following code:

`<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.6.2/jquery.min.js" type="text/javascript"></script>`

In many cases, this provides better performance than hosting your own version, due to Google's servers being optimized for low-latency, massively parallel content delivery.

improved version of this in the $() function. Not only is it easier to type, but it is also more sophisticated than the built-in function and supports multiple objects.

Adding Prototype to your pages requires only one file, prototype.js, and one <script> tag:

`<script type="text/javascript" src="prototype.js"></script>`

# jQuery

The first implementation of jQuery was introduced in 2006. What was originally an easy, cross-browser means DOM manipulation has subsequently become a stable, powerful library containing not just DOM manipulation tools, but many additional features that make cross-browser JavaScript coding much more straightforward and productive.

The library is currently up to version 1.6.2 and now also has an additional advanced user interface extensions library that can be used alongside the existing library to rapidly build and deploy rich user interfaces or add a variety of attractive effects to existing components.

Like the Prototype library described previously, jQuery has at its heart a sophisticated, cross-browser method for selection of page elements. The selectors used to obtain elements are based on a combination of simple CSS-like selector styles, so with the CSS techniques you learned in Part III, “Advanced Web Page Design with CSS,” you should have no problem getting up to speed with jQuery. For example, if you want to get an element that has an ID of someElement, all you do is use the following:

```
$("#someElement")
```

Or to return a collection of elements that have the someClass class name, you can simply use the following:

```
$(".someClass")
```

We can very simply get or set values associated with our selected elements. Let’s suppose, for example, that we want to hide all elements having the class name hideMe. We can do that, in a fully cross-browser manner, in just one line of code:

```
$(".hideMe").hide();
```