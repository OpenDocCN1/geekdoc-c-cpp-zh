And that's all! With only two lines of code, you called a SOAP web service from JavaScript and displayed the results with a declarative template. It's not complicated at all, right?

Sure it's not. Nevertheless, it is a so often used scenario that every line counts, and, therefore, the DataView control provides direct support for it. You can strip out the `<asp:>` tag, the web service call, and the success callback, and configure the web service URI directly on the DataView.

```
```html
<ul
    class="sys-template"
    sys:attach="dv"
    dv:autofetch="true"
    dv:dataprovider="~/Services/CountryService.asmx*"
    dv:fetchoperations="GetCountriesByName*"
    <li>
        <li>{{ Name }} ({{ Capital }})</li>
    </li>
</ul>
```
```

Code file [4-ServerSideData2-DataFromService.htm] available for download at Wrox.com

The dataProvider property of the DataView class can point to a JSON Web Service URI, or to an instance of a Sys.Net.WebServiceProxy object, or to any class that implements the Sys.Data.IDataProvider interface. In the fetchOperation property, you can define the name of the web method that you want to call. By setting the autoFetch property to true, you can ensure that you do not have to update the DataView manually. It will retrieve the data immediately from the data source when the page loads, or when the dataProvider or the fetchOperation property is changed.

If you want to call a web method that expects parameters, you must set the fetchParameters property as well:

```
```html
<ul
    id="countryFirst"
    class="sys-template"
    sys:attach="dv"
    dv:autofetch="true"
    dv:dataprovider="~/Services/CountryService.asmx*"
    dv:fetchoperations="GetCountries"
    dv:fetchparameters="{{ ( orderby: 'Capital', asc: false )}}"
    <li>
        <li>{{ Name }} ({{ Capital }})</li>
    </li>
</ul>
```
```

Code file [4-ServerSideData3-DataFromServiceWithParameters.htm] available for download at Wrox.com

Of course, you can even let the user select the ordering of the countries, as shown in Figure 19-13.

![](bbox=[0.65, 0.48, 0.9, 0.7])

FIGURE 19-13: The user can select the order of the records