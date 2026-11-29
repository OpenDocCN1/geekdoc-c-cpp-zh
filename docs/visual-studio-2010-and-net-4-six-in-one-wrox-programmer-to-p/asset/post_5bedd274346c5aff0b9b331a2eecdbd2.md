
Or, you can get the first li element in the document:

![](img/82380937858cf194794c233587bd3c1e_895_0.png)

```
Sys.get('li')
```

Code file [3.AjaxLibrary\02-Selector.htm] available for download at Wrox.com

You can also use the context parameter to scope the search, and get the first element within a parent element that has the ID of “continents”:

![](img/82380937858cf194794c233587bd3c1e_895_1.png)

```
Sys.get('li', Sys.get('#continents'))
```

Code file [3.AjaxLibrary\02-Selector.htm] available for download at Wrox.com

As you may have noticed, the method always returns a single element (the first match), and not an element set. Another thing to note is that the different types of searches (by component name, by ID, by class, or by element name) are not combined in a single selector. Both seem to be a very strict limitation of the Sys.get method, especially if you are familiar with the capabilities of the jQuery Library. The good news is that, if the jQuery Library is loaded into the page, and the selector is not in one of the previously mentioned formats, the call will automatically forwarded to jQuery. That means that you do not have to know whether the Microsoft Ajax Library or the jQuery Library resolves the query; you just use any syntax you want, and you work with the results.

Continuing the previous example, if you have jQuery, you can get not only the first, but also the last content with Sys.get:

![](img/82380937858cf194794c233587bd3c1e_895_2.png)

```
Sys.get('#continents .item:last')
```

Code file [3.AjaxLibrary\02-Selector.htm] available for download at Wrox.com

Or you can also get the fourth continent:

![](img/82380937858cf194794c233587bd3c1e_895_3.png)

```
Sys.get('#continents .item:eq(3)')
```

Code file [3.AjaxLibrary\02-Selector.htm] available for download at Wrox.com

Or you can even get the first “America” continent:

![](img/82380937858cf194794c233587bd3c1e_895_4.png)

```
Sys.get('#continents .item:contains("America")')
```

Code file [3.AjaxLibrary\02-Selector.htm] available for download at Wrox.com

As you can see, jQuery integrates pretty well with the Microsoft Ajax Library. As a result, you can use the advantages of both worlds in your application.

## The Script Loader

Earlier in this chapter, you saw how Microsoft split up the JavaScript files loaded by the ScriptManager to optimize the page load time. The same split script files can also be used in pure client-side code if you are using the Microsoft Ajax Library in the browser and no ASP.NET Ajax on the server. However, in this case, it is your responsibility to ensure that all the required files are loaded before you want to use them, and also that they are loaded in the correct order. This is where the new Script Loader can make your life easier.

Because the Microsoft Ajax Library consists of JavaScript files, the natural way of incorporating them into a web page is by using the declarative script tag in the page header:

```
<script type="text/javascript" src="MicrosoftAjax.js"></script>
```

However, JavaScript enables you to download external script files with imperative code, and the Script Loader of the Microsoft Ajax Library wraps this functionality and extends it with additional features. The Script Loader is implemented in the Sys.Loader type that resides in the very small (11 KB) Start.js file. The Start.js file is designed to be a bootstrapper for the whole Library, and that is the only script file you have to reference in a script tag. Because the Microsoft Ajax Library is available via the Microsoft Ajax CDN, you can also load it from there:

```
<script src="http://ajax.microsoft.com/ajax/beta/0911/Start.js" type="text/javascript"></script>
```

After the Start.js file is downloaded and parsed on the client, you can use the Sys.require method to define on which standard script files your code depends. For example, if you need history and jQuery support, you can load them like this:

```
<script src="Start.js" type="text/javascript"></script>
<script type="text/javascript">
Sys.require(
    [Sys.scripts.History, Sys.scripts.jQuery],
    function()
    {
    } // History and jQuery available here
);
</script>
```

The Sys.require method accepts three parameters, but, in most cases, you will probably call it with only two. In the first parameter, you can define the features that should be loaded. Table 19-1 shows the available split script file features, and you can use the Sys.scripts (which acts like an enum) value to reference them.

## TABLE 19-1: Available Split Script Files

| SCRIPT FILE NAME | SYS.SCRIPTS VALUE |
|---|---|
| MicrosoftAjaxAdoNet.js | AdoNet |
| MicrosoftAjaxApplicationServices.js | ApplicationServices |
| MicrosoftAjaxComponentModel.js | ComponentModel |
| MicrosoftAjaxCore.js | Core |
| MicrosoftAjaxDataContext.js | DataContext |
| MicrosoftAjaxGlobalization.js | Globalization |
| MicrosoftAjaxHistory.js | History |
| MicrosoftAjaxNetwork.js | Network |
| MicrosoftAjaxSerialization.js | Serialization |
| MicrosoftAjaxTemplates.js | Templates |
| MicrosoftAjaxWebServices.js | WebServices |
| jquery-1.3.2.min.js | jQuery |
| jquery.validate.min.js | jQueryValidate |

Features may also include *components*. So, for example, if you use the DataView and the Watermark components on the page, you do not have to know which script files contain them. You just load them via a single Sys.require call:

```
Sys.require([Sys.components.dataView, Sys.components.watermark]);
```

Because the Sys.require function loads the scripts asynchronously, you may find the second parameter useful, which is a callback that is called when all the features are available.

The Script Loader relies on metadata about every feature defined in the Start.js file via the Sys.loader.defineScripts method. Because you can also use this method to describe your custom script files, it is worth taking a look at how Microsoft did it (code fragment from Start.js):

```
loader.defineScripts
{
    releaseUrl: "*/MicrosoftAjax" + "(0).js",
    debugUrl: "*/MicrosoftAjax" + "(0).debug.js",
    executionDependencies: ["Core"]
},
{
    name: "Core",
    executionDependencies: null,
    isLoaded: !!window.Type
},
{
    name: "Serialization",
    isLoaded: !!Sys.Serialization
},
{
    name: "Network",
    executionDependencies: ["Serialization"],
    isLoaded: !!(Sys.Net && Sys.Net.WebRequest)
},
{
    name: "WebServices",
    executionDependencies: ["Network"],
    isLoaded: !!(Sys.Net && Sys.Net.WebServiceProxy)
}
// Additional lines omitted for clarity [...]
}
];
```

As you can see, the metadata description does not follow the object-oriented approach. Instead, it uses JavaScript literals to minimize code needed. The second parameter of the function contains the set of scripts to define custom metadata, and the first parameter contains a default set of properties that are applied to each defined script.

With every script, you can set the following properties:

- A unique name used to identify the script. The name is automatically added to the `Sys.scripts` collection as an alias, and you can use it to reference the script.
- A `releaseUrl` and a `debugUrl` that point to the minified and the verbose versions of the file. The loader automatically uses the correct version based on the URL of itself (`start.js` or `start.debug.js`), and the `Sys.debug` property. In addition to that, if you load the `Start.js` file from the Microsoft Ajax CDN, the subsequent files are also downloaded from the CDN instead of your server — except jQuery and jQuery Validate, which are always downloaded from the CDN. The `%` token is replaced with the value of the `Sys.loader.basePath` property, and the `(0)` token is replaced with the name of the script.
- A Boolean expression (in the `isLoaded` property) can be used to test if the script is already successfully loaded.
- A list of other scripts that should be loaded before the current script is loaded (dependencies property) or before the current script is executed (`executionDependencies` property).
- A list of other scripts (in the `contains` property) built into the script file. This is only used by composite scripts.
- Plugins, components, and behaviors that are implemented in the script.

Note the `executionDependencies` property, because this gives the real power to the Loader. Because the Loader has information about the script dependencies, you no longer have to worry about them! You just reference a feature, and you can be sure that all the required script files will be loaded at the time you want to use it.
