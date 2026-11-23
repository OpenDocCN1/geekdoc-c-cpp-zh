
public IEnumerable<R.Menu> Menus
{
    get
    {
        if (trackedMenus == null)
        {
            trackedMenus = new DataServiceCollection<R.Menu>(data);
            trackedMenus.Load(
                from m in data.Menus
                where m.CategoryId ==
                (ComboCategories.SelectedItem as R.Category).Id
                && m.Active
                select m);
        }
        return trackedMenus;
    }
}

The data grid from the XAML code maps to the Menus property with the Binding markup extension (XAML file EIDDataServicesSamples/ClientApp/MainWindow.xaml):

```
<DataGrid Grid.Row="2" ItemsSource="{Binding Path=Menus}"
    AutoGenerateColumns="False">
    <DataGrid.Columns>
    <DataGridTextColumn Binding="{Binding Path=Name}" />
    <DataGridTextColumn Binding="{Binding Path=Description}" />
    <DataGridTextColumn Binding="{Binding Path=Price}" />
    <DataGridTextColumn Binding="{Binding Path=CategoryId}" />
    </DataGrid.Columns>
</DataGrid>
```

Using the SelectionChanged event from the ComboBox to select a new category, the menus are retrieved again with the newly selected category in the handler method OnCategorySelection (code file EIDDataServicesSamples/ClientApp/MainWindow.xaml.cs):

```
private void OnCategorySelection(object sender, SelectionChangedEventArgs e)
{
    var selectedCategory = comboCategories.SelectedItem as R.Category;
    if (selectedCategory != null && trackedMenus != null)
    {
        trackedMenus.Clear();
        trackedMenus.Load(from m in data.Menus
        where m.CategoryId == selectedCategory.Id
        select m);
    }
}
```

> NOTE For more information about observable collections and the class ObservableCollection<T>, please consult Chapter 10, “Collections.”

## Object Tracking

The data service context keeps track of all the objects that have been retrieved. You can get information about the objects by iterating through the return of the Entities property; Entities returns a read-only collection of EntityDescriptor objects. The EntityDescriptor contains the entry itself, which can be accessed via the Entity property, and state information. The state of type EntityStates is an enumeration with the possible values Added, Deleted, Detached, Modified, or Unchanged. This information is used to keep track of changes and send a change request to the service.

To get information about the current entities associated with the data context, the handler method OnShowEntities is associated with the Click event of the Show Entities button. In the following code, the State, Identity, and Entity properties are used to write status information to the UI:

```
private void OnShowEntities(object sender, RoutedEventArgs e)
{
    var sb = new StringBuilder();
    foreach (var entity in data.Entities)
    {
        sb.AppendFormat("state = {0}, Element = {1}\n",
            entity.EntityState, entity.Identity, entity.Entity);
        this.textStatus.Text = sb.ToString();
    }
}
```

Figure 44-7 shows the running application with information about the objects tracked.

![](img/9fdff676649c44eb6299d9627f96c2c3_1457_0.png)

FIGURE 44-7

## Adding, Modifying, and Deleting Entities

To add new entities to the data service context and thus send the new objects later to the data service, you can add entries to the data service context with the AddObject method, or strongly typed variants such as AddToMenus and AddToCategories. You just have to fill the mandatory properties; otherwise, saving the state will not succeed.

Adding new objects sets the state to Added. The DeleteObject method of the data service context sets the state of an object to Deleted. If properties of an object are modified, the state changes from Unchanged to Modified.

Now you can invoke the method SaveChanges(), which sends HTTP MERGE requests to update entities, HTTP DELETE requests to delete entities, and HTTP POST requests to add new entities. The following code snippet invokes the asynchronous version of SaveChanges, BeginSaveChanges, and EndSaveChanges. This client proxy implements the async pattern that is converted to the task-based async pattern with the help of the method FromAsync:

```
private async void OnSave(object sender, RoutedEventArgs e)
{
    try
    {
        DataServiceResponse response = await Task<DataServiceResponse>.Factory.FromAsync(data.BeginSaveChanges, data.EndSaveChanges);
    }
    catch (DataServiceRequestException ex)
    {
        textStatus.Text = ex.ToString();
    }
}
```

## Operation Batching

Instead of sending DELETE and MODIFY requests for every entry in a collection, you can batch multiple change requests to a single network request. By default, every change is sent by using a single request when the BeginSaveChanges method is applied. Adding the parameter SaveChangesOptions.Batch to the BeginSaveChanges method combines all the change requests to a single network call with the $batch query option:

```
private async void OnSave(object sender, RoutedEventArgs e)
{
    try
    {
        DataServiceResponse response = await Task<DataServiceResponse>.Factory.FromAsync(SaveChangesOptions: data.BeginSaveChanges, data.EndSaveChanges, SaveChangesOptions.Batch, null);
    }
    catch (DataServiceRequestException ex)
    {
        textStatus.Text = ex.ToString();
    }
}
```

As the transferred data demonstrates, multiple HTTP headers are combined inside a single HTTP POST request, and split again on the server side. With the following HTTP POST request, you can see that the DELETE and MERGE requests are combined. The DELETE request deletes the menu with id 2; the MERGE request contains AtomPub information to update the menu with id 2:

```
POST /RestaurantDataService.svc/batch HTTP/1.1
User-Agent: Microsoft WCF Data Services
DataServiceVersion: 1.0;NetFx
MaxDataServiceVersion: 2.0;NetFx
Accept: application/atom+xml,application/xml
Accept-Charset: UTF-8
Content-Type: multipart/mixed; boundary=batch_24448a55-9e6f-4e88-853b-cdB5c1dc8c8d
Host: 127.0.0.1:31617
Content-Length: 1742
Expect: 100-continue

--batch_24448a55-9e6f-4e88-853b-cdB5c1dc8c8d
Content-Type: multipart/mixed;
boundary=changeset_8cb3192a-aceb-40b9-d919-dc2eee0e33b7

--changeset_8cb3192a-aceb-40b9-d919-dc2eee0e33b7
Content-Type: application/http
Content-Transfer-Encoding: binary

DELETE http://127.0.0.1:13617/RestaurantDataService.svc/Menus(4) HTTP/1.1
Host: 127.0.0.1:13617
Content-ID: 18

--changeset_8bc1382a-aceb-400b-9d19-dc2ee0e33b7
Content-Type: application/http
Content-Transfer-Encoding: binary

MERGE http://127.0.0.1:13617/RestaurantDataService.svc/Menus(2) HTTP/1.1
Host: 127.0.0.1:13617
Content-ID: 19
Content-Type: application/atom+xml;type=entry
Content-Length: 965

<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<entry xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices"
xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata"
xmlns="http://www.w3.org/2005/Atom"
category:scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme"
term="RestaurantModel.Menu" />
<title />
<author />
<name />
<updated>2009-08-01T19:17:43.4741882Z</updated>
<id>http://127.0.0.1:13617/RestaurantDataService.svc/Menus(2)</id>
<content type="application/xml">
<m:properties>
<d:Active m:type="Edm.Boolean">true</d:Active>
<d:Description>Lean and tender 8 oz. sirloin seasoned perfectly
with our own special seasonings and topped with seasoned
butter.</d:Description>
<d:Id m:type="Edm.Int32">2</d:Id>
<d:Name>Sirloin Steak</d:Name>
<d:Price m:type="Edm.Decimal">44.0</d:Price>
</m:properties>
</content>
</entry>
--changeset_8bc1382a-aceb-400b-9d19-dc2ee0e33b7--
--batch_2441845a-9ef9-4698-853b-cb5d1cdd8bd--
```

## SUMMARY

This chapter described the features of WCF Data Services, which brings the data model from the ADO.NET Entity Framework across multiple tiers. The technology that it is based on is WCF, by using connectionless, stateless communication sending AtomPub or JSON queries.

You're not only seen the server-side part of this technology but also the client-side part, where change information is tracked inside a data service context. The client-side part of WCF Data Services implements a LINQ provider, so you can create simple LINQ requests that are converted to HTTP GET/POST/PUT/DELETE requests.

The next chapter gives you information about Windows Workflow Foundation (WF), which allows graphically assigning different activities to form a workflow. Such workflows can describe a WCF service, and thus not only be used to host a workflow but also a WCF service.
