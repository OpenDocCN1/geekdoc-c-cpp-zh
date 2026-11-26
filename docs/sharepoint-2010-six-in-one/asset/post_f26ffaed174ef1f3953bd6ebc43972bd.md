
![](img/39df14430831d855c0b5afca90612649_329_0.png)

FIGURE 11-30

![](img/39df14430831d855c0b5afca90612649_329_1.png)

FIGURE 11-31

Click Finish to exit the Operation Configuration Wizard and save your ECT. To make sure this ECT can be used, you need to add one more operation. Right-click the StateProvince table and choose New Read Item Operation. When the Operation Configuration Wizard pops up, you can click Finish to complete the operation with the default values. Notice in Figure 11-32 that you now have two operations defined, and you also get a notification that your ECT is ready to be used in external lists. Save your ECT.

![](img/39df14430831d855c0b5afca90612649_330_0.png)

FIGURE 11-32

## Create Association

Now that you have two External Content Types with a relationship (both share a TerritoryID), you can create an association between the two. Associations are created in much the same way as operations. While still configuring the StateProvince ECT, right-click the StateProvince table again and select New Association as shown in Figure 11-33.

In the Association Configuration Wizard, click Browse to select a related External Content Type. Choose SalesTerritory and notice that the related identifier is automatically populated as in Figure 11-34.

![](img/39df14430831d855c0b5afca90612649_330_1.png)

FIGURE 11-33

![](img/39df14430831d855c0b5afca90612649_330_2.png)

FIGURE 11-34

Click Next, and on the Input Parameters screen, select the TerritoryID field and check the box for Map to Identifier. Click Next until you reach the Return Parameter screen. Here you need to further define the relationship between the two ECTs. Select the TerritoryID field and in the Properties window click the Click to Add hyperlink after Foreign Identifier. Choose to select a foreign identifier, then select SalesTerritory as the referenced External Content Type and StateProvince as the Association External Content Type. The final configuration should look similar to Figure 11-35. Now you can click Finish and save your changes to complete the association.

![](img/39df14430831d855c0b5afca90612649_331_0.png)

You have now seen how to create ECTs using SharePoint Designer 2010. In the next section, you learn how to create a very simple ECT using Visual Studio 2010.

## Building BCS Solutions Using Visual Studio

The process for creating an ECT in Visual Studio is quite a bit more involved than using SharePoint Designer. A number of factors contribute to the complexity of the approach:

- In SharePoint Designer you are presented with the option to create external systems and External Content Types. Visual Studio allows you to create only a BCS Model. Behind the scenes SharePoint Designer is also creating a BCS Model; however, SharePoint Designer presents you with a more simplified view.
- There are no wizards to create all operations quickly — you must create each operation by hand.
- You must write code to define your operations.

Though more complex, the ability to build BCS Models using .NET code provides a great deal of power and flexibility. Consider scenarios in which you need to connect to multiple services or databases. A wizard-driven approach to connecting with these various data sources is unlikely to meet all your needs. With custom code, you have the flexibility to do whatever is required to return the necessary data in whatever format is required.

The next example is a very simplified one meant to illustrate the difference in techniques and is not meant to be an in-depth exercise, which is meant well beyond the scope of this book. The example will, however, create a usable BCS Model.

### Create the Store Entity

To begin, open Visual Studio 2010 and select Business Data Connectivity Model from the list of installed Visual Studio project templates. Provide a name and location and then click OK to create the project as shown in Figure 11-36.

![](img/39df14430831d855c0b5afca90612649_332_0.png)

FIGURE 11-36

You will be prompted to select what type of solution should be generated, sandbox or farm. Because BDC Model Solutions apply to the entire farm you will have only the option to deploy as a farm solution. Enter the URL of a local SharePoint server and choose Validate to confirm that you have connectivity and access. Click Finish and your project will be created.

After your project has been created, you will see the BCS Model Browser in the main design window (shown on the left in Figure 11-37). You will also see the BDC Explorer window (shown on the right in Figure 11-37). Because the Business Data Connectivity Model Visual Studio project template contains sample data, you will see sample values appearing in both windows.

![](img/39df14430831d855c0b5afca90612649_333_0.png)

FIGURE 11-37

To configure the BCS Model you can start by renaming the existing objects. You'll make the required updates in three steps:

- Update the Model Browser window.
  - Change the name of the entity from Entity1 to Store.
  - Change the identifier name from Identifier1 to CustomerID.
- Update the BDC Explorer objects.
  - Rename the three instances of Identifier1 to CustomerID by selecting the objects and modifying their Name property in the Properties window.
  - Rename the two instances of Message to Name.
  - Rename the two instances of Entity1 to Store.
  - Rename the instance of Entity1List to StoreList.
- Update the related code-behind files.
- Rename the Entity1.cs file to Store.cs.
- Open the Store.cs file and make the following changes:
- Rename the property Identifier1 to CustomerID. When making the change, allow Visual Studio to handle the rename action across all references as shown in Figure 11-38.
- Rename the property Message to Name.

```
public partial class Store
{
    //TODO: Implement additional properties here. The
    public string CustomerID { get; set; }
    public string Name { get; set; }
}
```

FIGURE 11-38

Once these changes have been made your model should look like Figure 11-39, and selecting Build Solution from the Build file menu should yield no build errors.

![](img/39df14430831d855c0b5afca90612649_334_0.png)

FIGURE 11-39

Next you'll look at the StoreService.cs file, which contains the sample code provided by Visual Studio. You'll notice that there is one method defined for each of the operations defined in the Model Browser window (ReadList and ReadItem). Each of these methods has been configured to return sample Store entities. Ideally, each of these methods would contain the required actions needed to open a Store from the AdventureWorks database, but for simplicity you will work with just the sample data.

To deploy your custom BCS Model, simply press F5, and Visual Studio will attempt to deploy the solution to the local farm that was mentioned in creating the project. Behind the scenes, Visual Studio has created a SharePoint Feature and Solution file that is installed and deployed to the server. If the deployment is successful, Visual Studio will launch a web browser and take you to your SharePoint site. To work with your new model, create an external list using the steps outlined earlier in this chapter. If everything was configured properly, your external list should display a single object that displays when clicked on as shown in Figure 11-40.

![](img/39df14430831d855c0b5afca90612649_335_0.png)

FIGURE 11-40

Though this is obviously not a fair representation of the effort required to create a BCS Model using Visual Studio 2010, it should give you some insight into how the development experience changes as you move from SharePoint Designer to Visual Studio.

## BCS INTEGRATION WITH OFFICE

Now that you've seen how to create External Content Types with both SharePoint Designer and Visual Studio, as well as how to expose those ECTs inside SharePoint, you'll explore next how you can also consume your external data within Microsoft Office 2010.
