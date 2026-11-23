Just as with other WCF services, adding the service reference creates a client-side proxy of your service. You can then query the objects directly, and DS creates the appropriate URL from your LINQ query. You first instantiate a context to your service, and then make the query:

```
Dim context As New PubEntities(URL)
Dim authors = From c In context.authors
              Where a.state = "CA"
              Order By a.city Select a
For Each author In authors
    'do something with the author type here
Next
```

This provides a much more natural means of querying the service, regardless of whether it’s using JSON, Atom, or HTTP to make the request.

Add a new Windows Forms application to act as a client for the data service, and add a Service Reference to the project. Figure 12-41 shows one possible user interface. In this case, the list box on the left will be populated with the authors. Selecting an author will allow you to edit the properties using the fields on the right, or you can clear the fields to create a new author (see Figure 12-42).

![](bbox=[0.09, 0.4, 0.43, 0.64])

![](bbox=[0.47, 0.4, 0.82, 0.64])

```
Imports System.Data.Services.Client
Imports SimpleDataServiceClient.PubService

Public Class MainForm

    'update this to match your service
    Dim ServiceUri As Uri = New Uri("http://localhost:49233/PubsService.svc")
    Dim lqNewAs Boolean = True
    Dim IsDirty As Boolean = False

    Dim context As PubEntities

    Private Sub MainForm_Load(ByVal sender As Object,
                              ByVal e As System.EventArgs) Handles Me.Load
```