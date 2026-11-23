
## Using the AJAX Library JavaScript OOP Extensions

The AJAX Library includes an enhanced framework for defining types that uses an OOP-based system that maps closely to .NET Framework techniques. You can create namespaces, add types to namespaces, add constructors, methods, properties, and events to types, and even use inheritance and interfaces in type definitions.

In this section, you see how to implement the basics of this functionality, but you won’t look at events and interfaces here. These constructs are beyond the scope of this chapter.

### Defining Namespaces

To define a namespace, you use the `Type.registerNamespace()` function, for example:

```
Type.registerNamespace('ProSharp');
```

After you have registered a namespace you can add types to it.

### Defining Classes

Defining a class is a three-stage process. First, you define the constructor. Next, you add properties and methods. Finally, you register the class.

To define a constructor, you define a function using a namespace and class name, for example:

```
ProSharp.Shape = function(color, scaleFactor) {
    this._color = color;
    this._scaleFactor = scaleFactor;
}
```

This constructor takes two parameters and uses them to set local fields (note that you do not have to explicitly define these fields — you just have to set their values).

To add properties and methods, you assign them to the `prototype` property of the class as follows:

```
ProSharp.Shape.prototype = {
    get_color : function() {
        return this._color;
    },

    set_color : function(color) {
        this._color = color;
    },

    get_ScaleFactor : function() {
        return this._scaleFactor;
    },

    set_ScaleFactor : function(scaleFactor) {
        this._scaleFactor = scaleFactor;
    }
}
```

This code defines two properties by their get and set accessors.

To register a class, you call its `registerClass()` function:

```
ProSharp.Shape.registerClass('ProSharp.Shape');
```

### Inheritance

You derive a class in much the same way as creating a class but with some slight differences. You use the `initializeBase()` function to initialize the base class in the constructor, passing parameters in the form of an array:

```
ProSharp.Circle = function(color, scaleFactor, diameter) {
    ProSharp.Circle.initializeBase(this, [color, scaleFactor]);
    this._diameter = diameter;
}
```

You define properties and methods in the same way as before:

```
ProSharp.Circle.prototype = {
    get_diameter : function() {
        return this._diameter;
    },
    set_diameter : function(diameter) {
        this._diameter = diameter;
    },
    get_Area : function() {
        return Math.PI * Math.pow((this._diameter * this._scaleFactor) / 2, 2);
    },
    describe : function() {
        var description = "This is a " + this._color + " circle with an area of "
            + this.get_Area();
        alert(description);
    }
}
```

When you register the class, you provide the base class type as a second parameter:

```
ProSharp.Circle.registerClass('ProSharp.Circle', 'ProSharp.Shape');
```

You can implement interfaces by passing them as additional parameters, although, to keep things simple, you won't see details of here.

### Using User-Defined Types

After you have defined classes in this way, you can instantiate and use them with simple syntax. For example:

```
var myCircle = new ProSharp.Circle('red', 1.0, 4.4);
myCircle.describe();
```

This code would result in a JavaScript alert box, as shown in Figure 41-18.

![](img/70ec1e507fa16a933b9a183760a019c9_1297_0.png)

FIGURE 41-18 If you want to test this, run the PCSLibraryDemo project and click the Test OOP Functionality button.

## The PageRequestManager and Application Objects

Among the most useful classes that the AJAX Library provides are the PageRequestManager and Application classes. You will find PageRequestManager in the Sys.WebForms namespace and Application in the Sys namespace. The important thing about these classes is that they expose several events that you can attach JavaScript event handlers to. These events occur at particularly interesting points in the lifecycle of a page (for Application) or partial-page postback (for PageRequestManager) and enable you to perform operations at these critical times.

The AJAX Library defines event handlers in a similar way to event handlers in the .NET Framework. Every event handler has a similar signature, with two parameters. The first parameter is a reference to the object that generated the event. The second parameter is an instance of the Sys.EventArgs class or an instance of a class that derives from this class. Many of the events exposed by PageRequestManager and Application include specialized event argument classes that you can use to determine more information about the event. The following table lists these events in the order they will occur in a page that is loaded, triggers a partial-page postback, and is then closed.

| EVENT | DESCRIPTION |
| :--- | :--- |
| Application_init | This event is the first to occur in the lifecycle of a page. It is raised after all the JavaScript files have been loaded but before any objects in the application have been created. |
| Application_load | This event fires after the objects in the application have been loaded and been initialized. You will often use an event handler attached to this event to perform actions when the page is first loaded. You can also add an event handler to the load event of the Sys.Application object on a page, which is automatically defined as an event handler for this event. It sends event arguments by using a Sys.ApplicationLoadEventArgs object, which includes the isPartialLoad property that you can use to determine if a partial-page postback has occurred. Access this property with the get_isPartialLoad() accessor. |
| PageRequestManager_initializeRequest | This event occurs before a partial-page postback, before the request object is created. You can use the Sys.WebForms.InitializeRequestEventArgs event arguments properties to access elements that triggered the postback (postBackElement) and the underlying request object (request). |
| PageRequestManager_beginRequest | This event occurs before a partial-page postback, after the request object is created. You can use the Sys.WebForms.BeginRequestEventArgs event argument properties to access the element that triggered the postback (postBackElement) and the underlying request object (request). |
| PageRequestManager_pageLoading | This event is raised after a partial-page postback, before any subsequent processing occurs. This processing includes div elements that will be deleted or updated, which you can reference through the Sys.WebForms.PageLoadingEventArgs object by using the panelsDeleting and panelsUpdating properties. |
| PageRequestManager.pageLoaded | This event is raised after a partial-page postback, after UpdatePanel controls have been processed. This processing can include <div> elements that have been created or updated, which you can reference through the Sys.WebForms.PageRequestManagerPageLoadedEventArgs object by using the panelsCreated and panelsUpdated properties. |
| PageRequestManager.endRequest | This event occurs after the processing of a partial-page postback has completed. The Sys.WebForms.EndRequestEventArgs object passed to the event handler enables you to detect and process server-side errors (by using the error and errorHandled properties) as well as to access the response object through response. |
| Application.unload | This event is raised just before the objects in the application are disposed, which gives you a chance to perform final actions or clean up if necessary. |

You can add an event handler to an event of the Application object by using the static add_XXX() functions, for example:

```
Sys.Application.add_load(LoadHandler);
function LoadHandler(sender, args)
{
    // Event handler code.
}
```

The process is similar for PageRequestManager, but you must use the get_instance() function to obtain an instance of the current object, for example:

```
Sys.WebForms.PageRequestManager.getInstance().add_beginRequest(
    BeginRequestHandler);
function BeginRequestHandler(sender, args)
{
    // Event handler code.
}
```

In the PCSLibrary demo application, an event handler is added to the PageRequestManager.endRequest event. This event handler responds to server-side processing errors and displays an error message in a <span> element with an id of errorsDisplay. To test this method, click the Test Client-Side Error Display button, as shown in Figure 41-19.

![](img/70ec1e507fa16a933b9a183760a019c9_1299_0.png)
