

## 缓存用户控件的输出

User controls are not only good at modularizing your user interface, they're also great at caching portions of Web pages. User controls, therefore, fully support the @OutputCache directive, although they do so with some differences with ASP.NET pages, as outlined in Table 18-8.

A page that contains some dynamic sections cannot be cached entirely. What if the page also contains sections that are both heavy to compute and seldom updated? In this case, you move static contents to one or more user controls and use the user control's @OutputCache directive to set up output caching.

To make a user control cacheable, you declare the @OutputCache attribute using almost the same set of attributes we discussed earlier for pages. For example, the following code snippet caches the output of the control that embeds it for one minute:

```
<%@ OutputCache Duration="60" VaryByParam="None" %>
```

The Location attribute is not supported because all controls in the page share the same location. So if you need to specify the cache location, do that at the page level and it will work for all embedded controls. The same holds true for the VaryByHeader attribute.

The output of a user control can vary by custom strings and form parameters. More often, though, you'll want to vary the output of a control by property values. In this case, use the new VaryByControl attribute.

Note A user control is made cacheable in either of two ways: by using the @OutputCache directive, or by defining the PartialCaching attribute on the user control's class declaration in the code-behind file, as follows:

```
[PartialCaching(60)]
public partial class CustomersGrid : UserControl {
    ...
}
```

The PartialCaching attribute allows you to specify the duration and values for the VaryByParam, VaryByControl, and VaryByCustom parameters.

## Vary by Controls

The VaryByControl attribute allows you to vary the cache for each specified control property. For user controls, the property is mandatory unless the VaryByParam attribute has been specified. You can indicate both VaryByParam and VaryByControl, but at least one of them is required.

The following user control displays a grid with all the customers in a given country/region. The country/region is specified by the user control's Country property.

```
<%@ Control Language="C#" CodeFile="CustomersGrid.ascx.cs"
Inherits="CustomersGridByCtl" %>
<%@ OutputCache Duration="30" VaryByControl="Country" %>
<h3><% = DateTime.Now.ToString() %></h3>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
TypeName="Core35.DAL.Customers"
SelectMethod="LoadByCountry">
</asp:ObjectDataSource>
<asp:GridView ID="GridView1" runat="server" AutoGenerateColumns="False">
<Columns>
<asp:BoundField DataField="ID" HeaderText="ID" />
<asp:BoundField DataField="CompanyName" HeaderText="Company" />
<asp:BoundField DataField="ContactName" HeaderText="Contact" />
<asp:BoundField DataField="Country" HeaderText="Country" />
</Columns>
</asp:GridView>
```

Here is the code file of the user control:

```
public partial class CustomersGridByCtl : System.Web.UI.UserControl
{
public String Country;
protected void Page_Load(Object sender, EventArgs e)
{
if (!String.IsNullOrEmpty(Country))
{
ObjectDataSource1.SelectParameters.Add("country", Country);
GridView1.DataSourceID = "ObjectDataSource1";
}
}
}
```

The @OutputCache directive caches a different copy of the user control output based on the different values of the Country property. Figure 18-9 shows it in action.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_794_0.png)

FIGURE 18-9 Two pages created at different moments use the same user control output, as you can see from the creation time of the grid.

The strings you assign to VaryByControl can be properties of the user controls as well as ID property values for contained controls. In this case, you'll get a distinct cached copy for each distinct combination of property values on the specified control.

## The Shared Attribute

In Figure 18-9, you see two instances of the same page sharing the cached output of a user control. Try the following simple experiment. Make a plain copy of the page (say, page1.aspx), and give it another name (say, page2.aspx). You should have two distinct pages that generate identical output. In particular, both pages contain an instance of the same cacheable user control. Let's say that the cache duration of the user control is 30 seconds.

As the next step of the experiment, you open both pages at different times while the cache is still valid. Let's say you open the second page ten seconds later than the first. Interestingly enough, the two pages no longer share the same copy of user control output, as Figure 18-10 documents.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_795_0.png)

FIGURE 18-10 Distinct pages don't automatically share the output of the same user control.

By default, distinct pages don't share the output of the same cacheable user control. Each page will maintain its own copy of the user control response, instead. Implemented to guarantee total separation and avoid any sort of conflicts, this feature is far more dangerous than one might think at first. It might lead to flooding the Web server memory with copies and copies of the user control responses—one for each varying parameter or control property and one set for each page that uses the control. To allow distinct pages to share the same output of a common user control, you need to set the Shared attribute to true in the user control's @OutputCache directive.

<%@ OutputCache Duration="30" VaryByParam="None" Shared="true" %>

## Fragment Caching in Cacheable Pages

If you plan to cache user controls—that is, if you're trying for partial caching—it's probably because you just don't want to, or cannot, cache the entire page. However, a good question to ask is this: What happens if user controls are cached within a cacheable page? Both the page and the controls are cached individually, meaning that both the page's raw response and the control's raw responses are cached. However, if the cache duration is different, the page duration wins and user controls are refreshed only when the page is refreshed.

A cacheable user control can be embedded both in a cacheable page and in a wrapper-cacheable user control.

> **Important** Cacheable user controls should be handled with extreme care in the page's code. Unlike regular controls, a user control marked with the @OutputCache directive is not guaranteed to be there when your code tries to access it. If the user control is retrieved from the cache, the property that references it in the code-behind page class is just null.
> 
> if (CustomerGrid1 != null) {
>     CustomerGrid1.Country = "USA";
> }
> 
> To avoid bad surprises, you should always check the control reference against the null value before executing any code.

## Advanced Caching Features

The output caching subsystem has also a few other cool features to offer. They are caching profiles and post-cache substitution. In brief, caching profiles let you save a block of output caching-related settings to the configuration file. Post-cache substitution completes the ASP.NET offering as far as output caching is concerned. In addition to saving the entire page or only fragments of the page, you can now also cache the entire page except for a few regions.

## Caching Profiles

The @OutputCache directive for pages supports the CacheProfile string attribute, which references an entry under the <outputCacheProfiles> section in the web.config file:

```
<caching>
  <outputCacheSettings>
    <outputCacheProfiles>
      <add name="..." enabled="true|false" duration="..."
           location="..." sqlDependency="..."
           varyByControl="..." varyByCustom="..."
           varyByHeader="..." varyByParam="..."
           noStore="true|false" />
    </outputCacheProfiles>
  </outputCacheSettings>
</caching>
```

