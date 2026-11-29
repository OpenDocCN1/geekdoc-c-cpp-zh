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