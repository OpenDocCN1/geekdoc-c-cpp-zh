```
var authors = eval('(' + executor.get_responseData() + ')');
var msg = String.format("This sample is written by {0} {1}'.",
    authors[0].FirstName, authors[0].LastName);
$get('divResult').innerHTML = msg;
request.invoke();
})
```

Code file [3-AjaxLibrary/01-Basics.htm] available for download at Wrox.com

If you want to manage events, it is important to know the order of the client life-cycle events. The full page life cycle is out of the scope of this book. However, let's touch on this topic because there are some minor (but important) changes in this area.

The first event that is fired is the init event of the Sys.Application class that is raised after all scripts have been loaded, but before any objects are created. This event is raised only one time when the page is first rendered, and gives you a point in the life cycle to add your custom component to the page. To handle this event, you must subscribe to it with the Sys.Application.add_init method.

If you are not a component developer, you should use the load event that is raised after all scripts have been loaded, and all objects are created and initialized. You do not have to explicitly bind a handler to this event. Instead, you can create a function with the reserved name pageLoad. In ASP.NET 4, you can also use the Sys.onReady function to register a function that is called when the DOM is ready and when all required resources have been loaded.

In earlier versions of the Ajax Library, if you wanted the pageLoad method to be called before the window.onload event was raised, you had to manually call the Sys.Application.initialize method at the bottom of the page. From ASP.NET 4.0, this call is no longer required, because the pageLoad method is called immediately after the DOM content is finished loading and before the window.onload event.

# Working with DOM Elements

Earlier in this chapter, you saw examples of how to use the $get function to get a reference to a DOM element by its ID. While the $get function is very useful, modern Web 2.0 applications more and more often need more flexibility over how DOM elements are selected. The Microsoft Ajax Library 4 introduces a new helper function (named Sys.get) that allows selecting elements not only by their IDs, but also by their names or CSS classes. Sys.get is also capable of returning references to Ajax Library components.

The Sys.get function expects two parameters:

+   - selector — This is used to define what you are looking for.
+   - context — This is essentially the scope of the search.

If you omit the second parameter, the function searches the entire DOM.