JavaScript come to a halt (which it would do if the object doesn't exist), an error message alert is displayed to let you know this has happened.

This is achieved by using a pair of try() ... catch() functions. The first tries the code and passes execution to the second if there is an error.

You may wish to remove the alert() call in a production website so that your users won't see any errors that you might leave in your code. However, remember that trying to access a nonexistent object is a critical error that stops all program flow, and you really don't want to leave any such errors in your production code.

# How to Use It

This plug-in has two distinct modes. In the first it returns an object referred to by an ID string, while in the second it updates an object's property with a new value. In either case, if the object itself is passed to the plug-in (instead of its ID name) then the object is accessed directly, since there's no need to look it up.

Furthermore, in both lookup and property setting modes you can pass an array of objects and/or ID names. If you are looking up objects, the plug-in returns an array. If you are setting properties, all the objects have the specified property set to the given value, and those values are returned.

However, the value returned by the plug-in is really only of use when looking up an object, such as in the following, which are just four of the countless ways of using the plug-in:

```
objectname = O('mydiv')
O('copyrightspan').innerHTML = '&copy; 2011')
background = O('menu').style.backgroundColor
O('menu').style.color = 'yellow'
```

When you are assigning a value to one or more properties, as in the following examples, the returned value will simply be that of the assigned value, which is not that useful to you, except perhaps when you are debugging code:

```
O(objectname, 'innerHTML', '<h1>Heading Text</h1>')
O(Array['first', 'second', 'mouseover', 'mousehandler'])
```

As you will see throughout this book, the O() plug-in is used in a variety of different ways, and you will soon get used to thinking of it as the main way to access individual elements in a webpage.

**Note** Well known JavaScript frameworks, such as jQuery, Script.aculo.us Prototype, and many others, make use of a similar function to O(), but they usually call it $( ). Some add even more functionality to it than there is in the O() plug-in, which makes it even more powerful, but also more complicated too. The $ is a sensible choice of character for naming such functions as it's short and instantly recognizable. However I have deliberately not used the same convention precisely because other frameworks do use it. That way the plug-ins in this book should be less likely to conflict with third-party frameworks if you use them both on the same web pages.