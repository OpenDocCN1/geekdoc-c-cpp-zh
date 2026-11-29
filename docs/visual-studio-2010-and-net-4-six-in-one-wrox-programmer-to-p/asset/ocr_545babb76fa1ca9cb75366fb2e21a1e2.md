(<ul>...</ul> tags), the list items (<li>...</li>), the country name in bold (<b>...</b>), and the flag image (<img .../>). Because you have an array, you can write a for loop and iterate through all items in the array, and generate the HTML markup by concatenating the HTML tags and the country data, and, finally, display the result string in the innerHTML of a div:

```
var s = '<ul>';
for (var i = 0; i < countries.length; i++)
{
    s += '<li><b>';
    s += countries[i].Name;
    s += '</b> - ';
    s += countries[i].Capital;
    s += ' <img src="../images/';
    s += countries[i].Code;
    s += '.gif" />';
    s += '</li>';
}
s += '</ul>';
$get('divResult').innerHTML = s;
```

Code file [3 AjaxLibrary/03-MixCodeAndMarkup.htm] available for download at Wrox.com

Although this code is fairly simple, it is neither short nor easy to maintain. If you must change the design or restructure your page, you cannot do that only in a CSS style sheet or in the HTML markup — you must modify the code. This also means that a JavaScript developer is required every time, even if the modification is minor and related to the design, and not to the logic of the page. Writing or maintaining this kind of code is a fully manual task. Your developer environment can give you IntelliSense and syntax highlighting, but you have a fairly good chance that you will not get any designer support for it.

The root of the problem lies in mixing the code and the design. You have already seen this problem on the server side with classic ASP. It is solved by the separation of code and markup in ASP.NET, and an additional layer of abstraction was also introduced with data binding. Unfortunately, the HTML markup and the JavaScript language do not support this declarative approach. But, thanks to the new client-side DataView control and the Sys.Binding class, you can transform your data to HTML markup with imperative (and also in declarative) code in ASP.NET 4.0.

# Using the DataView Control

The coding nightmare of client-side data binding is solved by adding template functionality to the Microsoft Ajax Library in the form of the Sys.UI.DataView class. The DataView class acts as a client control, and behaves similarly to the server-side ListView control — it can have a data source, multiple templates, rendering, and user action events, and is capable of displaying either a single record or multiple records. Because you are used to it on server side, this control can be configured in declarative markup on the client, or can also be instantiated in JavaScript code.

To use the Microsoft Ajax templating engine on your page, you must first load the MicrosoftAjaxTemplates.js file that itself relies on Serialization, ComponentModel, and the Core script files — so do not forget to add them as well, and be careful with the order of the script references: