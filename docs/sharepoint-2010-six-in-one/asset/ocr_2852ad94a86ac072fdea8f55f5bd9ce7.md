Next you'll look at the StoreService.cs file, which contains the sample code provided by Visual Studio. You'll notice that there is one method defined for each of the operations defined in the Model Browser window (ReadList and ReadItem). Each of these methods has been configured to return sample Store entities. Ideally, each of these methods would contain the required actions needed to open a Store from the AdventureWorks database, but for simplicity you will work with just the sample data.

To deploy your custom BCS Model, simply press F5, and Visual Studio will attempt to deploy the solution to the local farm that was mentioned in creating the project. Behind the scenes, Visual Studio has created a SharePoint Feature and Solution file that is installed and deployed to the server. If the deployment is successful, Visual Studio will launch a web browser and take you to your SharePoint site. To work with your new model, create an external list using the steps outlined earlier in this chapter. If everything was configured properly, your external list should display a single object that displays when clicked on as shown in Figure 11-40.

![](bbox=[0.056, 0.386, 0.742, 0.683])

FIGURE 11-40

Though this is obviously not a fair representation of the effort required to create a BCS Model using Visual Studio 2010, it should give you some insight into how the development experience changes as you move from SharePoint Designer to Visual Studio.

# BCS INTEGRATION WITH OFFICE

Now that you've seen how to create External Content Types with both SharePoint Designer and Visual Studio, as well as how to expose those ECTs inside SharePoint, you'll explore next how you can also consume your external data within Microsoft Office 2010.