# classList and Older Versions of IE

Unfortunately, the classList property is only available in Internet Explorer version 10 and above, so if you want to support older versions of Internet Explorer, you could create a function that will add an extra class to an element, rather than just replace the current class. The addClass function takes the element and the new class name to be added as parameters. It uses a simple if block to check if the value of the element's className property is true. If it is, it will append the new class to the end of the current class; otherwise, it will simply set the new class as the element's class:

```
function addClass(element,newClass){
if (element.className) {
element.className = element.className + ' ' + newClass;
} else {
element.className = newClass;
}
return element.className;
}
```

Let's test this out on the wonderWoman element, which already has a class of hero:

```
addClass(wonderWoman,'warrior');
<< "hero warrior"
```

# Creating Dynamic Markup

So far we've looked at how to gain access to different elements of a web page and find out information about them. We've also looked at how to change the attributes of elements. In this section, we're going to learn how to create new elements and add them to the page, as well as edit elements that already exist and remove any unwanted elements.

# Creating An Element

The document object has a createElement() method that takes a tag name as a parameter and returns that element. For example, we could create a new list item as a DOM fragment in memory by writing the following in the console: