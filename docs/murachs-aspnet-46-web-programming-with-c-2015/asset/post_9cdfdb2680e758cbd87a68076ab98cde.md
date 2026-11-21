
- Reflection is a .NET feature that provides information about the compiled classes and methods at runtime.

- You can use the DataObject and DataObjectMethod attributes in the C# code for your data access classes to identify the classes and methods. These attributes determine what's in the drop-down lists in the Configure Data Source wizard.

- To provide paging and sorting for the data that's defined by an object data source, you have to configure the ObjectDataSource control and provide the C# code in the data access class that implements the paging and sorting.

## Exercise 17-1 Create a Customer List application

In this exercise, you'll develop an application that uses two object data sources to display a list of customers in a selected state. To make that easier, you'll start from an application that contains the data access class that will be used by the object data sources, along with the starting page, the database, image, and style sheets used by the page, and a Web.config file that contains a connection string to the Halloween database.

## Review the code in the data access class

- 1. Open the Ex17CustomerList application in the C:\aspnet46_cs directory.

- 2. Display the CustomerDB class in the Models folder, and notice that it contains three methods named GetAllStates, GetCustomersByState, and GetConnectionString. Also notice that the class is marked with a DataObject attribute and the GetAllStates and GetCustomersByState methods are marked with a DataObjectMethod attribute.

- 3. Review the code for the GetAllStates and GetCustomersByState methods to see that they both return an IEnumerable object. Specifically, the GetAllStates method returns a data reader object that contains the StateCode and StateName columns from the States table, and the GetCustomersByState method returns a data reader object that contains the LastName, FirstName, and PhoneNumber columns from the Customers table.

- 4. Add a drop-down list to the div element that follows the label in the first form group. Then, display the page in Design view, and select the Choose Data Source command from the smart tag menu to display the first step of the Data Source Configuration Wizard.

- 5. Select the option for creating a new data source, select Object from the second step of the wizard, and click OK to display the first Configure Data Source dialog box.

- 6. Display the drop-down list in this dialog box. If it doesn't contain the CustomerDB class, cancel out of the wizard, build the solution, and then start the wizard again. This time, the list should contain the CustomerDB class. Now, select this class and then click Next to display the second Configure Data Source dialog box.

- 7. Display the drop-down list in this dialog box to see that it contains both of the methods that are marked as select methods. Select the GetAllStates method and then click Finish to return to the first step of the Data Source Configuration Wizard.

- 8. Display the drop-down lists in the wizard to see that they're both empty. Then, enter "StateName" in the first drop-down list and "StateCode" in the second drop-down list.

- 9. Enable auto postback for the drop-down list you just created, and change the ID attribute to an appropriate value.

- 10. Add a GridView control to the div element in the second form group, and bind it to a new object data source that gets its data from the GetCustomersByState method of the CustomerDB class. This method should get the value of its parameter from the drop-down list.

- 11. Run the application, display customers from different states, and notice that the widths of the columns in the GridView change depending on the data they contain.

- 12. Return to Design view, display the Fields dialog box for the GridView control, and notice that the Auto-generate Fields option is selected.

- 13. Remove the check mark from the Auto-generate Fields option, and then add three bound fields for the three columns that are returned by the GetCustomersByState method. To do that, you'll need to manually enter the column name for the DataField property, and you'll need to add a column header for the HeaderText property.

- 14. Display the page in Source view, and add an ItemStyle element for each bound field that uses the CssClass property to set the width of the field to the Bootstrap col-xs-3 class.

- 15. Name the GridView control grdCustomers. Then, generate an event handler for the PreRender event of the GridView control, and add this statement to the event handler:

```
grdCustomers.HeaderRow.TableSection = TableRowSection.TableHeader;
```

- 16. Run the application again to see how this looks. Then, close the browser window.

## How to use model binding and the Entity Framework

Up until now, you've used data source controls to bind data from a database to a data control. Now you'll learn how to use the Entity Framework and model binding to bind data directly to a data control.

| Section | Page |
|---------|------|
| How to create an Entity Data Model | 640 |
| How to start an Entity Data Model with the Entity Data Model Wizard | 640 |
| How to choose the version and data objects | 642 |
| How to work with the Entity Data Model Designer | 644 |
| How to use LINQ to Entities | 646 |
| How to retrieve data from a single table | 646 |
| How to load related objects | 646 |
| How to update an existing row | 648 |
| How to delete an existing row | 648 |
| How to provide for concurrency | 648 |
| How to add a new row | 650 |
| How to use model binding to display data | 652 |
| How to select data | 652 |
| How to use IntelliSense to work with model binding | 654 |
| How to filter data | 656 |
| How to provide for sorting and paging | 658 |
| A Product List application | 660 |
| The aspx file | 662 |
| The code-behind file | 664 |
| How to use model binding to update, insert, and delete data | 666 |
| How to provide for updates, inserts, and deletes | 666 |
| The starting code that's generated for update, insert, and delete methods | 668 |
| How to complete the methods for updating, inserting, and deleting data | 670 |
| How to handle concurrency and data validation exceptions | 672 |
| How to use a data access class with model binding | 674 |
| A Product Maintenance application | 676 |
| The operation of the application | 676 |
| The methods used for binding | 676 |
| The aspx file | 678 |
| The code-behind file | 682 |
| The ProductDB class | 684 |
| How to use data annotations to validate data | 688 |
| How to create a Code First model from an existing database | 688 |
| How to work with data annotations | 690 |
| How to store data annotations in a separate file | 690 |
| Perspective | 692 |

## How to create an Entity Data Model

The Entity Framework, or just EF, is a component of ADO.NET that provides another way to work with the data in a database. Its goal is to address the mismatch that often exists between the tabular structure of a relational database and the objects used in an application. To resolve this problem, the Entity Framework uses an Entity Data Model that maps the objects used by an application to the relational model of the database. This model translates queries into a form that the database understands, and it translates the data that's returned from the database into the objects that are used by the application. It can also submit changes made to those objects to the database. In the topics that follow, you'll learn the basic skills for creating an Entity Data Model.

## How to start an Entity Data Model with the Entity Data Model Wizard

The easiest way to create an Entity Data Model is to use the Entity Data Model Wizard as shown in figure 18-1. To start this wizard, you can use any of the standard techniques to display the Add New Item dialog box. Since you'll typically store the Entity Data Model in the Models folder, for example, you can display the Add New Item dialog box by right-clicking on this folder and selecting Add→New Item. Then, you can select the Data group, select the ADO.NET Entity Data Model template, and enter the name you want to use for the model.

When you click the Add button, the first step of the wizard is displayed. You can see this dialog box at the top of this figure. It lets you choose one of four ways to create the data model. The first option creates the data model from an existing database and then lets you work with it using the Entity Framework Designer. The second option creates an empty data model and then lets you use the designer to design it from scratch. The third option creates an empty data model and then lets you write the code for the model from scratch. And the fourth option creates a data model from an existing database and then lets you work with it using code. In this chapter, you'll learn how to use the first and last options.

The second step of the wizard that's shown in this figure lets you specify the database connection you want to use. If the connection already exists, you can select it from the drop-down list. In this example, the Halloween database file you've seen throughout this book is selected. As you can see, the connection string that's generated includes information EF needs, as well as information about the provider and the database to be accessed.

If the connection you need doesn't already exist, you can click the New Connection button and then use the Connection Properties dialog box that's displayed. This dialog box is identical to the dialog box that's displayed when you create a new connection from the Data Source Configuration Wizard, which you used in chapter 13.
