
![](img/855329d412afe94041d9d66af91073f1_869_0.png)

### FIGURE 24-20

This is effectively the same as the Feature manifest from the previous example except that the elements are split into three manifests, rather than being included in one.

To see the solution manifest, double-click Package.package in the Solution Explorer (you may need to expand the Package folder) and select the Manifest tab at the bottom of the designer. You should see something similar to the following (also shown in Figure 24-21):

```xml
<Solution
    xmlns="http://schemas.microsoft.com/sharepoint/"
    SolutionId="7aa0dc0-d8d3-4bf1-a99b-271ddddde713e">
    <Assemblies>
        <Assembly
            Location="SimpleFeatureVisualStudio.dll"
            DeploymentTarget="GlobalAssemblyCache">
        </Assembly>
    </Assemblies>
    <FeatureManifests>
        <FeatureManifest Location="SimpleFeatureVisualStudio_Feature1\Feature.xml" />
    </FeatureManifests>
</Solution>
```

The big difference between this manifest and the one used in the previous example is the inclusion of the Assembly element. This directs SharePoint to deploy the assembly for this project into the global assembly cache (GAC). This project does not include any Visual Basic code so the presence of the element is inconsequential.

You are now ready to test. Press F5 and several things will happen: Visual Studio will build the package and deploy it, it will activate the Feature in the site you indicated you want to use for testing, it will attach the debugger to the appropriate worker process, and it will launch the site in your browser. To confirm that everything worked as expected, ensure that the Contacts list was created and populated with data and that you can navigate to Contacts.aspx using the menu option that was added to the Site Actions menu. Close the browser to stop your debugging session.

![](img/855329d412afe94041d9d66af91073f1_870_0.png)

### FIGURE 24-21

Now let's deploy and use the project as a sandboxed solution. Select the project in the Solution Explorer and set the Sandboxed Solution property to True in the Properties Window. Pressing F5 this time will remove the farm solution deployed previously and then deploy the sandboxed solution and activate the Feature. The end-user experience from this point should be exactly the same as before.

Those of you who are new to SharePoint development may not appreciate it, but this is a huge improvement over anything that was available in the past. To sweeten the story even further, Microsoft has gone to great lengths to make tooling for SharePoint extensible, so you can look forward to additional tools being released by Microsoft and the SharePoint developer community.

## THE SHAREPOINT 2010 OBJECT MODELS

It's quite likely that by this point in the chapter you are wondering whether any actual coding is done when customizing SharePoint. Of course, the answer is yes. Developers can use the server object model, the client object models, or the SharePoint Web services to interact with the functionality and data exposed by SharePoint 2010. Which one of these mechanisms you use will depend on the type of application you are building and where it will run.

The server object model is designed to be used when writing code that will run as part of a SharePoint Web application. If you create a Web Part, site or application page, or write an event handler to work with a Feature or a list, you'll be using the server object model. You may also use the server object model in a client application as long as it runs on a server that is part of the SharePoint farm. This practice is not common and is generally restricted to custom administration utilities.

The client object models (.NET managed, JavaScript, and Silverlight) are designed to be used in situations where you cannot use the server object model. The .NET managed object model can be used in client or ASP.NET Web applications targeting .NET 3.5 or later. The JavaScript object model can be used in client-side code running in pages or Web parts that are hosted in SharePoint. The Silverlight object model can be used in Silverlight applications or controls that run inside or outside the context of SharePoint.

The final option is to use the SharePoint Web services. These can be used in all of the places we’ve discussed so far (on the server, on the client, in JavaScript, and in Silverlight). Because the need for the Web services has, for the most part, been replaced by the client object models, the SharePoint Web services are not covered in this chapter.

### Server Object Model

You’ve waited long enough to see some code so let’s dive right in. The canonical “Hello, World” example for SharePoint is a console application that loops through the lists in a site and displays the items for each list.

Open Visual Studio 2010 and select File -> New Project from the main menu. Select the Visual Basic node in the Installed Templates, select the Console Application item template, set the Name to ServerObjectModel, and click OK (see Figure 24-22).

![](img/855329d412afe94041d9d66af91073f1_871_0.png)

Two other project settings need to be set to ensure that this application is compatible with SharePoint 2010. Because this application will be using the server object model, it will only be able to be run on a server in the SharePoint farm and will effectively run in the context of SharePoint; therefore, it needs to target the .NET Framework 3.5 and a 64-bit CPU. Right-click on the project in the Solution Explorer and select Properties, select the Compile tab, scroll down to the bottom of the settings and click the Advanced Compile Options button, and configure the Advanced Compiler Settings dialog as shown in Figure 24-23.

The server object model contains types that map to the common architectural concepts in SharePoint. The types we will use in the example are SPSite, SPWeb, SPList, and SPListItem, which map to a site collection, a site, a list, and a list item, respectively.

![](img/855329d412afe94041d9d66af91073f1_872_0.png)

### FIGURE 24-23

The server object model is implemented in the Microsoft.SharePoint.dll. Add a reference to this assembly, which you’ll find on the .NET tab of the Add Reference dialog.

Getting back to the code for the console application, the first thing you need to do is get access to the site you want to inspect. You can’t create a SPWeb object directly, so you need to get an object representing the parent site collection and use one of its properties or methods. Because the site we want is the root site in the collection, we’ll use the RootWeb property.

Update Module1.vb to look like the following:

```vb
Imports Microsoft.SharePoint

Module Module1
    Sub Main()
        Dim siteUrl = "http://localhost/sites/demo/"
        Using site As New SPSite(siteUrl)
            Dim web = site.RootWeb
        End Using
    End Sub
End Module
```

### Code snippet from Module1.vb

Note that the SPSite object is instantiated with a Using statement. Both the SPSite and SPWeb objects hold references to unmanaged resources that need to be cleaned up in a timely manner. Not doing so can have significant adverse effects on the performance and resource usage of your applications. The rule of thumb is that if you create an instance of an SPSite or SPWeb, you should ensure that it is disposed. If you get a reference to the SPSite or SPWeb from a property of another object, you should not dispose.

Inside the Using statement, loop through the lists contained in the site and write out the name of the list to the console. Hidden lists and document libraries should be skipped:

```vb
For Each list As SPList In web.Lists
    If Not list.Hidden AndAlso _
        list.BaseType <> SPBaseType.DocumentLibrary Then
        Console.WriteLine(list.Title)
    End If
Next
```

After you display the title of the list to the console, display the title of each item in the list:

```vb
For Each item As SPListItem In list.Items
    Console.WriteLine(vbTab + item.Title)
Next
```

The completed code should look like the following.

```vb
Imports Microsoft.SharePoint

Module Module1
    Sub Main()
        Dim siteUrl = "http://localhost/sites/demo/"
        Using site As New SPSite(siteUrl)
            Dim web = site.RootWeb
            For Each list As SPList In web.Lists
                If Not list.Hidden AndAlso _
                    list.BaseType <> SPBaseType.DocumentLibrary Then
                    Console.WriteLine(list.Title)
                    For Each item As SPListItem In list.Items
                        Console.WriteLine(vbTab + item.Title)
                    Next
                End If
            Next
        End Using
    End Sub
End Module
```

Press Ctrl+F5 to run the application. If your test site still has the Contacts list created in one of the previous sample Features, you should see output similar to that shown in Figure 24-24.

![](img/855329d412afe94041d9d66af91073f1_873_0.png)
