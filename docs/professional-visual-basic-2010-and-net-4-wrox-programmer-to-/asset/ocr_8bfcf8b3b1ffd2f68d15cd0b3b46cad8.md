After the call to ExecuteQuery, loop through the lists you just retrieved and write out the name of the list to the console. Hidden lists and document libraries should be skipped:

```
For Each list As List In lists
    If Not list.Hidden AndAlso _
        list.BaseType <> BaseType.DocumentLibrary Then
        Console.WriteLine(list.Title)
    End If
Next
```

Code snippet from Module1.vb

After you display the title of the list to the console, display the title of each item in the list. This needs to be done a little differently than the last example. Instead of the list type having an Items property, the client object model encourages you to limit the information crossing the wire by exposing an GetItems method that executes a CAML query. You only need the value of the Title property for each item, so that is all you will retrieve:

```
Dim xml = <View>
                      <ViewFields>
                          <FieldRef Name="Title" />
                      </ViewFields>
                  </View>

Dim query As New CamlQuery()
query.ViewXml = xml.ToString()
Dim items = list.GetItems(query)
context.Load(items)
context.ExecuteQuery()

For Each item In items
    Console.WriteLine(vbTab + item("Title"))
Next
```

Code snippet from Module1.vb

The completed code should look like the following:

```
Imports Microsoft.SharePoint.Client

Module Module1
    Sub Main()
        Dim siteUrl = "http://localhost/sites/demo/"
        Using context As New ClientContext(siteUrl)
            Dim web = context.Web
            Dim lists = web.Lists
            context.Load(lists)
            context.ExecuteQuery()
            For Each list As List In lists
                If Not list.Hidden AndAlso _
                    list.BaseType <> BaseType.DocumentLibrary Then
                    Console.WriteLine(list.Title)
                    Dim xml = <View>
                                <ViewFields>
                                    <FieldRef Name="Title" />
                                </ViewFields>
                            </View>
                    Dim query As New CamlQuery()
                    query.ViewXml = xml.ToString()
```