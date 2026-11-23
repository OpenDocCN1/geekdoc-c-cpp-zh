
These two templates are identical, apart from the way your data will be accessed: through LINQ to SQL or the ADO.NET Entity Framework, respectively. Which of these templates you choose depends entirely on personal preference. The core functionality of a dynamic data web site is the same for both templates.

The downloadable code for this chapter includes two web sites, PCSDynamicDataDemoLinq and PCSDynamicDataDemoEntities, that contain uncustomized versions of sites that use the MagicShop.mdf database.

## Adding a Data Source

Once you have created a site using either of the templates that are available, the next thing to do is to add a data source. This means adding a new item to your project, using either the LINQ to SQL classes or ADO.NET Entity Model template (either of which should be added to the App_Code directory of a web site as a best practice). Before you do that, you may also want to add a local copy of your database to the App_Data directory of your web site, unless you are using a remote data source.

If you are using the MagicShop.mdf database as a test, then depending on the site template you are using, you can do the following (after adding the database to the App_Data directory):

- For LINQ to SQL, add LINQ to SQL classes with the filename MagicShop.dbml, and then once the file is added, add all tables from the MagicShop.mdf database to the designer.

- For ADO.NET Entities, add an entity model called MagicShop.edmx, and in the Add New Item Wizard, use the default settings and add entries for all tables in the database.

## Configuring Scaffolding

There is one more step to perform before the initial build of your dynamic data web site is complete. You must configure your data model for scaffolding in the Global.asax file for the web site. Apart from differences in explanatory comments, this file is identical in both site template types. If you inspect the file, you will see that scaffolding for the web site is configured through a model, which is defined at the application level as follows:

```
private static MetaModel s_defaultModel = new MetaModel();
public static MetaModel DefaultModel
{
    get
    {
        return s_defaultModel;
    }
}
```

The Global.asax file accesses this model in the RegisterRoutes() method, called in the Application_Start() handler. This method also configures dynamic data routing in the web site, which you'll look at later in this chapter. The method contains the following commented-out line of code (split over two lines here for clarity):

```
//DefaultModel.RegisterContext(typeof(YourDataContextType),
//    new ContextConfiguration() { ScaffoldAllTables = false });
```

Configuring the model simply requires you to uncomment this code and supply the appropriate data context type for your data model. You can also change the ScaffoldAllTables property to true initially to instruct the model to provide scaffolding for all available tables. Later, you may want to revert this change, as you will probably want a finer degree of control over exactly what scaffolding is created (including what data is visible in the site, what is editable, and so on), as you will see later in this chapter.

The following code is required for a LINQ to SQL site accessing the MagicShop.mdf database with the LINQ to SQL classes as described in the previous section:

```
DefaultModel.RegisterContext(typeof(MagicShopDataContext),
    new ContextConfiguration() { ScaffoldAllTables = true });
```

For the ADO.NET Entities version of this site, the code is as follows:

```
DefaultModel.RegisterContext(typeof(MagicShopModel.MagicShopEntities),
new ContextConfiguration() { ScaffoldAllTables = true });
```

code snippet PCSDynamicDataDemoEntities/Global.asax

## Exploring the Result

At this point, everything is in place to test the default dynamic data web sites. The end result is identical regardless of which template you use. If you look at Default.aspx in a browser, the display appears as shown in Figure 42-4.

![](img/70ec1e507fa16a933b9a183760a019c9_1314_0.png)

FIGURE 42-4

This page shows a list of links to each of the tables in the database along with some additional information, defined in the Default.aspx page as follows:

```
<%@ Page Language="C#" MasterPageFile="~/Site.master" CodeFile="Default.aspx.cs"
Inherits="_Default" %>

<asp:Content ID="HeadContent" ContentPlaceHolderID="head" Runat="Server">
</asp:Content>

<asp:Content ID="Content1" ContentPlaceHolderID="ContentPlaceHolder1"
Runat="Server">
<asp:ScriptManagerProxy ID="ScriptManagerProxy1" runat="server" />

<h2 class="DDSubHeader">My tables</h2>

<br /> <br />

<asp:GridView ID="Menu1" runat="server" AutoGenerateColumns="false"
CssClass="DDGridView" RowStyle-CssClass="td" HeaderStyle-CssClass="th"
CellPadding="6">
<Columns>
<asp:TemplateField HeaderText="Table Name" SortExpression="TableName">
<ItemTemplate>
<asp:DynamicHyperLink ID="HyperLink1" runat="server"><%#
Eval("DisplayName") %></asp:DynamicHyperLink>
</ItemTemplate>
</asp:TemplateField>
</ItemTemplate>
<asp:TemplateField>
<ContentTemplate>
</asp:GridView>
</asp:Content>
```

code snippet PCSDynamicDataDemoEntities/Default.aspx and PCSDynamicDataDemoLinq/Default.aspx

A lot of the display code is contained in the master page and the CSS file for the web site, which won't be listed here to save space. The important sections of the preceding code is the GridView control, which contains a DynamicHyperLink control that renders the link to a table. Data is bound to the GridView control from code-behind as follows (reformatted slightly for clarity):

```
protected void Page_Load(object sender, EventArgs e)
{
 System.Collections.IList visibleTables =
 ASP.global_asax.DefaultModel.VisibleTables;
 if (VisibleTables.Count == 0)
 {
 throw new InvalidOperationException(
 "There are no accessible tables. Make sure that at least one data"
 + " model is registered in Global.asax and scaffolding is enabled"
 + " or implement custom pages.");
 }
 Menu.DataSource = visibleTables;
 Menu.DataBind();
}
```

code snippets PCSDynamicDataDemoEntities/Default.aspx.cs and PCSDynamicDataDemoLinq/Default.aspx.cs

This extracts the list of visible tables from the model (in this case, all the tables, because scaffolding is provided for all of them as discussed earlier), each of which is described by a MetaTable object. The DynamicHyperLink controls intelligently render links to pages for the tables based on properties of these objects. For example, the link for the Customers table is as follows:

/PCSDynamicDataDemoLinq/Customers/list.aspx

Obviously, the web site has no such page defined; instead, routing is used as described in the first part of this chapter to generate content for this link. If you click on the link, you'll see a listing page for the Customers table, as shown in Figure 42-5.

![](img/70ec1e507fa16a933b9a183760a019c9_1315_0.png)

FIGURE 42-5

This page is generated from templates, which are stored in the code for the site and are discussed in the next section. You can use the links on this page to inspect, edit, insert, and delete records, as well as to traverse associations between tables. The View Orders link for each customer will display any orders for that particular customer — on a page that includes a drop-down list of customers that you can use to view orders for different customers if you want to.

If you click on Edit for a customer, you will see an edit customer view as shown in Figure 42-6.

![](img/70ec1e507fa16a933b9a183760a019c9_1316_0.png)

FIGURE 42-6

The template system used by a dynamic data web site enables you to customize what is shown for each column in a table according to what data type it is. Or you can make further customizations that are unique to columns that you specify; you really do have a lot of flexibility here.

> The ID values used in the MagicShop.mdf database are stored as integer values. It is also common for databases to use GUID ID values (using the uniqueidentifier SQL type). These are currently not handled perfectly by dynamic data web sites and, although workarounds are possible, there is currently no ideal solution.

What you have seen in this section is that, even with the default settings, dynamic data can get you up and running very quickly. Now, you may think that this case of use comes at a cost, namely flexibility. In fact, this is not the case. Using some very simple techniques, you can completely customize how dynamic data web sites work, as you will see in the next section.

## Customizing Dynamic Data Web Sites

There are a number of ways in which you can customize dynamic data web sites to get exactly the effect you want. These range from simply modifying the HTML and CSS for the templates to customizing the way in which data is rendered though code and attribute modifications. In this section, you’ll look at a few of these, starting with how to customize scaffolding — which, among other things, can affect the visibility of primary key values as noted in the previous section.

## Controlling Scaffolding

In the sample dynamic data web sites you have seen so far in this chapter, scaffolding was configured automatically for all tables (and all columns of those tables). This was achieved by setting the
