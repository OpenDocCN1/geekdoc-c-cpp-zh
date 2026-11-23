
![](img/a2ee65fa12dec630c30eee1873b57f84_89_0.png)

FIGURE 3-16: Database Connection Properties dialog box

After clicking OK on the Connection Properties dialog box, Visual Studio will be back in the Entity Data Model Wizard. Click Next to continue.

On the Choose Your Database Objects step of the wizard, check Tables, leave the rest of the settings at their defaults, and click Finish, as shown in Figure 3-17.

![](img/a2ee65fa12dec630c30eee1873b57f84_89_1.png)

FIGURE 3-17: Data Model Wizard Choose Objects dialog box

With the data model created, the next step is to add the OData service. Right-click the ODataDerbyService project and select Add New Item. From the Add New Item dialog box, in the Installed Templates tree select the Web node and then select WCF Data Service. Name it DerbyService.svc and then click the Add button as shown in Figure 3-18.

![](img/a2ee65fa12dec630c30eee1873b57f84_90_0.png)

FIGURE 3-18: Add new WCF Data Service

Visual Studio has done almost all of the work to make OData expose the database as a web service. To make the service access the data model created earlier, open the DerbyService.svc.cs class and find the comment /* TODO: put your data source class name here */. Replace that comment with DerbyNamesEntities like this:

```
public class DerbyService : DataService<DerbyNamesEntities>
```

Now the service is connected to the data. However, by default OData doesn't expose any of the data for security reasons. To expose the two tables from the model, uncomment this line:

```
config.SetEntitySetAccessRule("MyEntityset", EntitySetRights.AllRead);
```

and change the string "MyEntityset" to "*" like this:

```
config.SetEntitySetAccessRule("*", EntitySetRights.AllRead);
```

The final DerbyService.svc.cs file should look like Figure 3-19.

![](img/a2ee65fa12dec630c30eee1873b57f84_91_0.png)

FIGURE 3-19: The final DerbyService.svc.cs file

That is all the configuration required to configure an OData service. Build the project, run the project, and if Visual Studio doesn't point the browser to the DerbyService.svc URL, navigate to /DerbyService.svc/. Figure 3-20 shows results in Google Chrome.

![](img/a2ee65fa12dec630c30eee1873b57f84_91_1.png)

OData is showing DerbyNames and Leagues collections are available.

In the browser address bar add /DerbyNames after DerbyService.svc. The service responds with an XML document showing the DerbyNames from the database. Notice the DerbyNames XML document isn't color coded — this is because the content type request header is application/atom+xml instead of application/xml. OData uses the Atom and AtomPub format to represent collections. Also notice the DerbyNames XML document has links like <id>http://localhost:25457/DerbyService.svc/DerbyNames(1)</id>. That link is to the URL showing the DerbyName with a primary key of 1. This starts to show the power of OData. OData provides many querying capabilities. The document is telling consumers how to query the service for a particular instance of a collection item.

FIGURE 3-20: Chrome displaying service results

To expand upon the querying capabilities, enter this URL:

```
/DerbyService.svc/DerbyNames?$filter=League%20eq%20'Lansing%20Derby%20Vixens'
```

The query string is telling the OData service to return items from the DerbyNames collection where League is equal to "Lansing Derby Vixens." OData responds by returning all the players in the system from the Lansing Derby Vixens league as shown in Figure 3-21.

![](img/a2ee65fa12dec630c30eee1873b57f84_92_0.png)

OData does have the capability to return JSON. Unfortunately, the WCF Data Services implementation does not implement the $format query parameter specified in the OData specification. Instead, the WCF Data Services implementation responds with JSON only when the HTTP accept request header is set to "application/json". Unfortunately, some programming platforms do not support changing request headers. The following procedure shows how to make the service return JSON without modifying the request headers on the client.

First, the service code needs to have access to all incoming requests before the requests are put into the OData pipeline. To get access to the requests, right-click the ODataDerbyService project and select Add New Item. In the Add New Item dialog box Installed Template tree, select Web. From the Templates select Global Application Class. Click the Add button to create the codefile in the project as shown in Figure 3-22.

![](img/a2ee65fa12dec630c30eee1873b57f84_93_0.png)

FIGURE 3-22: Add New Global Application Class dialog box

The Global class has a method named Application_BeginRequest, which is called when an HTTP request enters the application. This is a good spot to change the HTTP accept request header before WCF Data Services processes the request. To change the request header, insert the following line in the Application_BeginRequest method:

```
protected void Application_BeginRequest(object sender, EventArgs e)
{
    HttpContext.Current.Request.Headers["accept"] = "application/json";
}
```

Unfortunately, the ASP.NET Development Server does not allow modifying the request headers, but IIS 7.5 does. For this method to work in the debug environment requires using IIS Express instead of the ASP.NET Development Server. To change the environment, right-click the ODataDerbyService project and click Properties. From the properties window navigation tree select the Web tab. In the Web tab find the Servers section and select the radio button for Use Local IIS Web Server. Mark the Use IIS Express checkbox and accept the Project URL, as shown in Figure 3-23.

![](img/a2ee65fa12dec630c30eee1873b57f84_94_0.png)

FIGURE 3-23: ODataDerbyService Project Properties dialog box

Close the property window to save the changes. Build the project, run it, and change the browser URL to /DerbyService.svc/DerbyNames?$filter=League%20eq%20'Lansing%20Derby%20Vixens'.

The document is now returned in JSON instead of XML as shown in Figure 3-24.

![](img/a2ee65fa12dec630c30eee1873b57f84_94_1.png)

FIGURE 3-24: Chrome showing JSON result

For this query, changing the format to JSON resulted in a 75 percent reduction in the size of the document.

OData also enables inserting and updating data. Open the `DerbyService.svc.cs` file and change the `config.SetEntitySetAccessRule` second parameter from `EntitySetRights.AllRead` to `EntitySetRights.All`. This will make all data in all tables readable and writable. To set rights on a specific table use a line like this: `config.SetEntitySetAccessRule("tableName", EntitySetRights.All);`

To insert a player name, submit the following HTTP request programmatically or using a tool like Fiddler (discussed in the later “Debugging” section):

```
POST http://localhost:255457/DerbyService.svc/DerbyNames HTTP/1.1
User-Agent: Fiddler
Host: localhost:25457
content-type: application/json
Content-Length: 108

{"Name": "gravityworks",
"Number": "infinity",
"League": "Lansing Derby Vixens",
"DateAdded": "2012/04/30"
}
```

OData is a great choice for applications that are dealing with CRUD operations. Instead of writing boilerplate code to read, update, delete, and insert data, OData gives a robust set of operations with little work.

## Using ASP.NET MVC 3

ASP.NET MVC is a web framework released by Microsoft. It follows the model-view-controller pattern. This separation provides benefits such as easy testability and providing different views of the same model. These features make ASP.NET MVC a great choice for creating web services.

This walkthrough assumes the following software is installed:

- ASP.NET 4.0
- ASP.NET MVC 3
- Visual Studio 2010
- IIS 7.5
- Microsoft SQL Server 2008 R2

To get started you need a project. Open Visual Studio and select File ▶ New Project. From the New Project dialog box, select the Web node from the Installed Templates tree and then select ASP.NET MVC3 Web Application. Name the project MVCDerbyService and click OK to create the project as shown in Figure 3-25.
