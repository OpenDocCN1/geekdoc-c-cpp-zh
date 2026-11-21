
## How to create a web site that consumes a WCF service

After you create a WCF service application, you can create a client web site that consumes the service. Because any web site can be a client web site, you can use any of the skills you've learned in this book to develop it. Then, you can add a reference for the service you want to use to the client web site, and you can write code or use server controls that consume the service.

### The Edit Categories page of the WCF client web site

Figure 23-6 shows two views of the Edit Categories page that will consume the WCF Category web service. This page consists of two server controls. The first one is a drop-down list that lists all the categories in the database. Since its AutoPostBack property is set to True, this page posts back to the server whenever the user selects a new category.

The second control is a DetailsView control that displays all the data for the category that's selected in the drop-down list. In the first screen in this figure, you can see that the Costumes category is selected and the CategoryID, LongName, and ShortName fields of that category are displayed.

However, this DetailsView control is configured to let a user edit and delete existing categories, and to insert new ones. As a result, link buttons that allow for these operations are shown in the bottom row of the control.

The second screen in this figure shows the DetailsView control when it's in Insert mode, which goes into when the New link button is clicked. Then, the user can enter the data for a new category and click either the Insert or Cancel link button to finish the operation.

### The Edit Categories page of the WCF client web site

![](img/5851b0288f4f8850a77a096ee3768af3_766_0.png)

### The Edit Categories page of the WCF client web site in Insert mode

![](img/5851b0288f4f8850a77a096ee3768af3_766_1.png)

### Description

- The Edit Categories page consists of a drop-down list that displays the categories, and a DetailsView control that displays the details of the category selected by the drop-down list.
- In default mode, the DetailsView control displays the data in the selected category. But the links in the bottom row let the user edit, delete, and add a category.
- In Insert mode, the user can enter the data for a new category and then click on the Insert or Cancel link to complete the operation.

## How to add a WCF service reference to a client web site

To make a WCF service available to a client web site, you add a reference to the service in the client site by using the Add Service Reference dialog box, as shown in figure 23-7. If your client web site is in the same solution as your WCF web service, you can just click the Discover button. Otherwise, you'll need to enter the URL of the service. The easiest way to get that URL is to copy it from a web browser that's displaying the service, or to copy it from the Test Client window you saw in figure 23-5.

It's important to note that in order to add a reference like this, the host web site must be running. That's why this figure describes two ways that you can have your host and your client running at the same time. The easiest way is to put them both in the same solution. However, having each in its own solution is almost as easy, and it provides a more “real world” feel of the host and the client being in different places.

Once you click Discover or enter the URL and click Go, the service will be displayed in the Services list. Then, you can expand this service to see the service contract, service interface, and operations of the interface, although you don't need to do that to add the reference. Finally, you enter the name you want to use for the service's namespace and click the OK button. In this example, that name is CategoryService.

When you add a reference to a WCF service to a web site, Visual Studio creates a proxy class that provides access to the operations and data types that are defined by the service, and it creates a folder for the service reference under the App_WebReferences folder in the Solution Explorer. This folder has the name that you entered for the namespace in the Add Service Reference dialog box. If you expand this folder, you can see the configuration files for the service. Since these files are generated for you automatically, you don't need to understand the code that they contain. But if you're curious about how these files work, you can display them in the Text Editor.

Before I go on, you should realize that if the port number for the development server that's used to run the host web site is different from the port number that's used for the service reference, the client web site won't be able to locate the service. If, for example, you try to run the client web site for this chapter after you download from our web site, it won't work. To fix that, you need to delete the folder for the service reference from the App_WebReferences folder. Then, you need to start the host web site and use its URL to add a service reference back to the client web site.

### The Add Service Reference dialog box

![](img/5851b0288f4f8850a77a096ee3768af3_768_0.png)

### Two ways to have a client and service run simultaneously in IIS Express

- Add the client web site to the same solution using the FILE->Add->New Web Site command. Or, if the web site already exists, use the FILE->Add->Existing Web Site command to add it. After the web site is added, right-click it and select Set as StartUp Project.
- Open and run the service in Visual Studio. Then, open another instance of Visual Studio to create and run the client web site.

## How to add a web service reference to a web site

- With the web service running, use the WEBSITE->Add Service Reference command, or right-click the project and select Add Service Reference. That displays the Add Service Reference dialog box.
- If the web site is in the same solution as the service, click the Discover button. Otherwise, paste the URL for the service into the Address text box and click the Go button. Then, enter a namespace for the service and click OK. Visual Studio will create a folder for the service reference under the App_WebReferences folder in the Solution Explorer.

### Description

- When you add a service reference to a client, the service must be running. Then, Visual Studio creates a proxy class that provides access to the operations and data types that are defined by the service.

## How to consume a WCF service

Figure 23-8 shows two ways to consume a WCF service from a client web site after you add the reference to it. The first example shows how to do it with C# code. This code first creates an instance of the proxy class for the service. The proxy class consists of the name of the class that defines the service, appended with "Client". For example, the type name for the service named CategoryService is CategoryServiceClient. Since Visual Studio provides IntelliSense support for working with WCF proxy classes, working with the proxy in code is the same as working with any other type of object in code.

Once you create a proxy class object, you can use it to call the operations the service provides. To do that, you use the same techniques that you use to execute a method of any other object. In this example, the code calls the GetCategoryById operation of the proxy object and passes a hard-coded id value to it. Then, it stores the Category object that's returned by this operation in a variable of the Category type. Next, it loads a string variable with the Category object's LongName property. Finally, it closes the proxy object because it's a best practice to always close the proxy object when you are done with it.

It's important to remember that you need to include the namespace of the service when working with its proxy. This namespace is the same as the name you entered in the Add Service Reference dialog box. In this example, a fully-qualified name is used, but you can add a using statement for the namespace so it's easier to refer to the proxy object.

The second way to consume a WCF service from a client web site is with data sources and data-bound controls. The second example in this figure shows the aspx code for the drop-down list and DetailsView controls of the Edit Categories page that you saw in figure 23-6. These server controls are bound to ObjectDataSource controls, and the data source controls use the same fully-qualified type name that is in the first example. Then, the data source controls use the operations, or methods, of the proxy for their select, insert, update, and delete methods.

You configure an ObjectDataSource control to work with a WCF proxy class in the same way that you do for any other data access object, by clicking on the smart tag and then choosing Configure Data Source. However, you may need to uncheck the Show Only Data Components check box to see the WCF proxy class in the drop-down list. Remember that you want to choose the object whose name ends with "Client".

In this example, the aspx code for the DetailsView control has event handlers set up for its OnItemDeleted, OnItemInserted, and OnItemUpdated events. This, however, isn't required for working with a WCF service, but is particular to this page. All three of these event handlers just call the DataBind() method of the drop-down list control to reload the data for the list. If, for example, a category is deleted, the dvCategory_ItemDeleted method of the code-behind file is called, which reloads the data for the drop-down list so the deleted category won't be in it any more.
