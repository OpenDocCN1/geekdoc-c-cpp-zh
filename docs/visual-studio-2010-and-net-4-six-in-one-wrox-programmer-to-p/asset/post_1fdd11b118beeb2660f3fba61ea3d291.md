

In Figure 19-12, you can see what is rendered by the browser after the user clicks on the United States record.

Let's analyze this code step by step. The master view is the HTML `ul` element, and the details view is the `div` underneath. Both HTML elements have the `DataView` attached, because the `DataView` is able to display a single record and also multiple records. In the master view, the `select` command is implemented with the default behavior without any custom event handler. Only the `selectedItemClass` property is defined to highlight the selected country on the UI.

As you saw before, when the user selects a record, its data item is loaded into the `selectedData` property of the `DataView`. This is the value the details view is bound to by using the `$find` method to get the `Sys.UI.DataView` instance attached to the master HTML element, and use it as the data source object. If you want to write more compact code, you can express the same by using the `$` prefix and the ID of the HTML element:

```
dv:data*= " binding selectedData, sources:( ${master } ) "
```

Code file [3-AjaxLibrary/15-MasterDetail.htm] available for download at Wrox.com

The `selectedData` property will contain a country record. Therefore, you can bind to its `Name`, `Capital`, and `Code` properties. This code also utilizes a custom `StringConverter` to get the flag image URL based on the country code using the `String.format` method:

```
Sys.converters.stringConverter = function(value, binding) {
    return String.format(binding.format, value);
}
```

Code file [3-AjaxLibrary/15-MasterDetail.htm] available for download at Wrox.com

Because live binding is used, the changes to the `selectedData` property are propagated to the details view that will refresh itself automatically. In addition to that, because the data is bound to an `input` element in the details view, and that is, by default, a two-way binding, if the user changes the capital name in the textbox, the new value appears in the master view after the textbox loses the focus. Note that this can happen because the master and the details view essentially use the same data source, the `countries` object array.

## Working with Server-Side Data

Earlier, you saw examples of how to use the client-side `DataView` control to display and manage data that comes from a local data source. However, in real-world scenarios, the data is stored on the server, so you must add additional steps to download it to the client, and then upload the changes

- Please select a country.
- Austria (Vienna)
- Australia (Canberra)
- Brazil (Brasília)
- Canada (Ottawa)
- Spain (Madrid)
- Finland (Helsinki)
- Greece (Athens)
- Netherlands (Amsterdam)
- Sweden (Stockholm)
- Slovakia (Bratislava)
- United Kingdom (London)
- United States (Washington, D.C.)

![](img/82380937858cf194794c233587bd3c1e_919_0.png)

United States
Capital: Washington, D.C.

FIGURE 19-12: Master-detail view

back to the server. The Microsoft Ajax Library fully supports interoperating with web services, Ajax-enabled WCF services, and ADO.NET Data Services on the server.

To port the country example to the server, first create a Country class in C# that encapsulates all country-related data:

```
public class Country
{
    public string Name;
    public string Code;
    public string Capital;

    public Country()
    {
    }

    public Country(string name, string code, string capital)
    {
        this.Name = name;
        this.Code = code;
        this.Capital = capital;
    }
}
```

Code file [App_Code\Country.cs] available for download at Wrox.com

Then, create a new ASMX web service called CountryService with a private static countries list, and initialize it with country data:

```
[WebService(Namespace = "http://balassy.spaces.live.com/Samples/")]
[System.Web.Script.Services.ScriptService]
public class CountryService : System.Web.Services.WebService
{
    private static List<Country> countries = new List<Country>()
    {
        new Country("Austria", "at", "Vienna"),
        new Country("Australia", "au", "Canberra"),
        new Country("Brasil", "br", "Brasilia")
        // Add more countries here..
    };
}
```

Code file [App_Code\CountryService.cs] available for download at Wrox.com

You may notice that the ScriptService attribute is added to the web service class. This attribute is required if you want to access the web service from JavaScript, and, actually, that is all you have to add to your code to Ajax-enable your web service.

Finally, add the web service methods you want to publish for your clients.

```
[WebMethod]
public Country[] GetCountriesByName()
{
    return this.GetCountries("Name", true);
}
```

```
[WebMethod]
public Country[] GetCountries( string orderby, bool asc )
{
    Func<Country, string> keySelector;
    switch( orderby )
    {
        case "Name":
            keySelector = new Func<Country, string>( c => c.Name );
            break;
        case "Code":
            keySelector = new Func<Country, string>( c => c.Code );
            break;
        case "Capital":
            keySelector = new Func<Country, string>( c => c.Capital );
            break;
        default:
            keySelector = new Func<Country, string>( c => c.Name );
            break;
    }
    IEnumerable<Country> result = asc ?
        CountryService.countries.OrderBy( keySelector ) :
        CountryService.countries.OrderByDescending( keySelector );
    return result.ToArray();
}
```

Code file [App_Code\\CountryService.cs] available for download at Wrox.com

In this scenario, two methods are added to the service class, and both return the list of countries.
The GetCountries is a universal method that allows the client to specify the sorting and direction
of the result array. The GetCountriesByName is simpler, because it does not accept any parameters
and always returns the countries ordered by their names.

At this point, you can just press Ctrl+F5 in Visual Studio and test your web service in the browser.
Note that Visual Studio opens the CountryService.asmx URI directly, and a test page is generated
automatically. On the test page, you can find a link (CountryService.asmx?WSDL) to the Service
Description required by the service clients to build their client-side proxies.

However, if you want to call this web service from JavaScript, the ASP.NET run-time can generate
for you a fully featured client-side proxy in JavaScript on-the-fly. To get this proxy, all you have to
do is change the URI to CountryService.asmx/jsdebug. By adding /jsdebug, you get the more
readable debug version of the proxy; by adding /js you can get the minified release version.

It's worth stopping for a moment and exploring the generated script proxy that contains two classes:

```
...
CountryService.registerClass('CountryService', Sys.Net.WebServiceProxy);
...
Country.registerClass('Country');
...
```

Because the server-side Country class is used in the web service interface, a similar class is also generated for the client. To call the web service, you get a class called CountryService that derives from the Sys.Net.WebServiceProxy base class.

Now that you have a fully featured proxy class that hides the details of the web service SOAP call, you can display the countries on the client. First, create a DataView without specifying the data source:

```
<ul
id="countryList"
class="sys-template"
sys:attach="dv">
<li>
{{ Name :{{ Capital }} }}
</li>
</ul>
```

Code file [4-ServerSideData\1-WebService.htm] available for download at Wrox.com

To access the proxy class, add a script reference to the /js or /jsdebug URL:

```
<script type="text/javascript" src="CountryService.asmx/jsdebug"></script>
```

Code file [4-ServerSideData\1-WebService.htm] available for download at Wrox.com

With the proxy class, call the web service when the page is fully loaded. Before that, take a moment to reconsider what is happening under the hood.

The only way to initiate an HTTP request from the client is to use the XMLHttpRequest object in the browser, and that is what the Sys.Net.WebServiceProxy class uses as well. However, the XMLHttpRequest calls are asynchronous. Therefore, all service proxy methods accept a success and a failure callback method reference. That means that, although the GetCountriesByName method does not have any parameter on the server, when you call it on the client, you must pass at least a success callback reference to process the results:

```
function pageLoad()
{
CountryService.GetCountriesByName(onSuccess);
}

function onSuccess(results)
{
$find('countryList').set_data(results);
}
```

Code file [4-ServerSideData\1-WebService.htm] available for download at Wrox.com

The success callback receives the return value of the web method as a parameter. Because you know that it is the country list you want to display, you can get the DataView component by using the $find method, and set the data property of it.

