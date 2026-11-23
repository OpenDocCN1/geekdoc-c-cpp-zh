
namespace Wrox.ProCSharp.DataServices
{
    public class RestaurantDataService : DataService<RestaurantEntities>
    {
        // This method is called only once to initialize service-wide policies.
        public static void InitializeService(DataServiceConfiguration config)
        {
            config.SetEntitySetAccessRule("Menus", EntitySetRights.All);
            config.SetEntitySetAccessRule("Categories", EntitySetRights.All);
            config.DataServiceBehavior.MaxProtocolVersion =
                DataServiceProtocolVersion.V2;
        }
    }
}

Now, you can use a web browser to invoke queries as before to this data service; for example, you can use http://localhost:13617/RestaurantDataService.svc/Menus to receive the AtomPub of all menus from the database. Next, you create a client application that makes use of the client part of Data Services.

> NOTE With a large database you shouldn't return all the items with a query. Of course, the client can restrict the query to request a specified limited number of items. However, you can trust the client! With configuration options you can restrict limits on the server. For example, by setting config.MaxResultsPerCollection you can restrict the number of items that are returned from a collection to a specified maximum. You can also configure the maximum batch count, the maximum number of objects on an insert, and the maximum depth of objects in the tree. Alternatively, to allow any query, you can define service operations as shown in the section “Additional Service Operations.”

## Using the WCF Data Service Client Library

Earlier in this chapter, you read how a .NET client application can be created that simply sends HTTP requests by using the HttpClient class. The client part of Data Services, with the namespace System.Data.Services.Client, offers functionality for the client to build HTTP requests. The two most important classes with this namespace are DataServiceContext and DataServiceQuery<TElement>. DataServiceContext represents the state that is managed on the client. This state keeps track of objects that are loaded from the server as well as all changes made on the client. DataServiceQuery<TElement> represents an HTTP query to a data service.

![](img/9fdff676649c44eb6299d9627f96c2c3_1452_0.png)

FIGURE 44-6

To create a data proxy and entity classes to be used on the client, you need metadata information. The Data Service offers metadata by using the $metadata query string:

```
http://localhost:13617/RestaurantDataService.svc/$metadata.
```

With this information a service reference can be added to the client application project to create a proxy class and entity classes. With the Restaurant data service, the class RestaurantEntities that derives from the base class DataServiceContext is created, which can be used as a proxy. Entity classes Menu and Category to keep the data are created as well. The entity classes implement the interface INotifyPropertyChanged, which makes it easy to be kept informed about changes from the UI.

## Data Service Context

Now you can use the data service context RestaurantEntities to send a query to the data service. A variable of the service context is defined in the code-behind of the WPF window, in the class MainWindow. To avoid conflict with the Menu class that's generated for the data service and the Menu control from WPF, a namespace alias is defined with the alias name R, for Restaurant, to reference the generated classes from the service reference (code file EDMDataServicesSamples/ClientApp/MainWindow.xaml.cs):

```
using System;
using System.Collections.Generic;
using System.Data.Services.Client;
using System.Linq;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using R = Wrox.ProCSharp.DataServices.RestaurantService;

namespace Wrox.ProCSharp.DataServices
{
    public partial class MainWindow : Window
    {
        private R.RestaurantEntities data;
        private DataServiceCollection<Menu> trackedMenus;
    }
```

The instance of the RestaurantEntities is created in the constructor of the MainWindow class. The constructor of the data service context requires a link to the service root. This is defined within the application configuration file and accessed from the strongly typed settings:

```
public MainWindow()
{
    var serviceRoot = new Uri(Properties.Settings.Default.RestaurantServiceURL);
    data = new R.RestaurantEntities(serviceRoot);
    data.SendingRequest += data_SendingRequest;

    InitializeComponent();
    this.DataContext = this;
}
```

The content of the application configuration file used to reference the data service is shown here (config file EDMDataServicesSamples/ClientApp/app.config):

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <configSections>
        <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >
            <section name="Wrox.ProCSharp.DataServices.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
        </sectionGroup>
    </configSections>
<applicationSettings>
    <Wrox.ProCSharp.DataServices.Properties.Settings>
        <setting name="RestaurantServiceURL" serializeAs="String">
            <value>http://localhost:11361/RestaurantDataService.svc/</value>
        </setting>
    </Wrox.ProCSharp.DataServices.Properties.Settings>
</applicationSettings>
</configuration>
```

With the SendingRequest event, the data service context invokes the handler every time a request is sent to the service. The method data_SendingRequest is associated with the SendingRequest event and receives information about the request in the SendingRequestEventArgs argument. With SendingRequestEventArgs, you can access request and header information. The request method and URI retrieved from the Method and RequestURI properties is written to the textStatus control in the UI (code file EDMDataServicesSamples/ClientApp/MainWindow.xaml.cs):

```
void data_SendingRequest(object sender, SendingRequestEventArgs e)
{
    var sb = new StringBuilder();
    sb.AppendFormat("Method: {0}\n", e.Request.Method);
    sb.AppendFormat("Uri: {0}\n", e.Request.RequestUri.ToString());
    this.TextStatus.Text = sb.ToString();
}
```

The data service context RestaurantEntities enables you to retrieve entities from the service; tracks the entities that have been retrieved; enables you to add, delete, and change entities inside the data context; and keeps the state of the changes for sending update requests.

## LINQ Query

The data service context implements a LINQ provider to convert LINQ requests to HTTP requests. The Categories property of the MainWindow class defines a LINQ query by using the data context to return all categories:

```
public IEnumerable<R.Category> Categories
{
    get
    {
        return from c in data.Categories
               orderby c.Name
               select c;
    }
}
```

The ComboBox in the XAML code defines a binding to this property to display all categories (XAML file EDMDataServicesSamples/ClientApp/MainWindow.xaml):

```
<ComboBox x:Name="comboCategories" Grid.Row="0"
    ItemsSource="{Binding Categories}"
    SelectionChanged="OnCategorySelection">
    <ComboBox.ItemTemplate>
        <DataTemplate>
            <TextBlock Text="{Binding Path=Name}" />
        </DataTemplate>
    </ComboBox.ItemTemplate>
</ComboBox>
```

With the help of the SendingRequest event, the LINQ query to access all categories is converted to an HTTP GET request with the following URI:

```
Method: GET
Url: http://localhost:13617/RestaurantDataService.svc/Categories()?$orderby=Name
```

The Categories property of the RestaurantEntities class returns a DataServiceQuery<Category>. DataServiceQuery<T> implements IQueryable, and thus the compiler creates expression trees from the LINQ query that are analyzed and converted to an HTTP GET request.

> NOTE LINQ queries are covered in Chapter 11, “Language Integrated Query.”

You can also create a LINQ query to get only the menus from the category Soups:

```
var q = from m in data.Menus
 where m.Category.Name == "Soups"
 orderby m.Name
 select m;
```

This translates the following URI:

```
filter=Category/Name eq 'Soups'$orderby=Name.
```

The query can be expanded by using Data Services query options. For example, to include the relationship and get all categories with the selected menus, add AddQueryOption with $expand and the parameter value Category:

```
var q = from m in data.Menus.AddQueryOption("$expand", "Category")
 where m.Category.Name == "Soups"
 orderby m.Name
 select m;
```

This modifies the query as follows:

```
Menus()?$filter=Category/Name eq 'Soups'&$orderby=Name&$expand=Category
```

The DataServiceQuery<T> class also offers the Expand method for this particular query option:

```
var q = from m in data.Menus.Expand("Category")
 where m.Category.Name == "Soups"
 orderby m.Name
 select m;
```

## Observable Collections

To keep the user interface informed about collection changes, Data Services contains the collection class DataServiceCollection<T>. This collection class is based on observableCollection<T>, which implements the interface INotifyCollectionChanged. WPF controls register with the event of this interface to keep informed about changes in the collection so that the UI can be updated immediately.

The Menus property creates a new DataServiceCollection<T> if one was not already created, and fills the collection with menus from a selected category by using a LINQ query. The retrieved entities are associated with the data service context data as the context is passed with the constructor of the DataServiceCollection<T> (code file EDMDataServicesSamples/ClientApp/MainWindow.xaml.cs):
