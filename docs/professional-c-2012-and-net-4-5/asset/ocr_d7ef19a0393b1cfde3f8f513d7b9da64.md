a ValidationSummary control; and with the validation controls, the Text property should be set to a string that is shown in case of an error. With the sample page, the Text properties are set to *, and the ErrorMessage properties keep the value from the previous code snippet.

The result is shown in Figure 40-11. Here, both RequiredFieldValidator validation controls apply, and thus the values for the ErrorMessage properties are shown in the ValidationSummary control. With each of the failing validation controls, the value of the Text property is displayed.

![](bbox=[0.6, 0.08, 0.88, 0.23])

FIGURE 40-11

# Validation Groups

If the page contains multiple submit-type buttons with different areas of validation, validation groups can be assigned. If validation groups are not used, with every postback all the controls are verified to be correct. With the page shown in Figure 40-12, if the user clicks the Register button, only the controls that belong to this part should be validated; and if the user clicks the Submit button, only these controls should be validated. This issue is solved by setting the ValidationGroup property of the first group of validation controls as well as the Button control to “Register”, and the second group of validation controls to “Event”. Clicking the button causes only the validation controls “Event” belonging only to the validation controls from the same group.

![](bbox=[0.51, 0.27, 0.88, 0.49])

FIGURE 40-12

# ACCESSING DATA

Data access can be very simple using data controls from ASP.NET. A lot is possible without writing a single line of C# code. Controls in the category Data belong to two different groups: data sources and UI controls. Data sources are used to access data, such as by using the ADO.NET Entity Framework or DataSets. UI controls define different looks, such as the GridView and the DetailsView.

The following table describes the data source controls.

| DATA SOURCE CONTROL | DESCRIPTION |
|---|---|
| AccessDataSource | Used to access Microsoft Access databases. |
| EntityDataSource | Makes use of the ADO.NET Entity Framework to read and write data. |
| LinqDataSource | Used to access LINQ to SQL. This mapping tool has been mostly replaced by the ADO.NET Entity Framework. |
| ObjectDataSource | This can be used to access custom objects with static or instance members to return list of objects, and offers methods to add and update objects. |
| SiteMapDataSource | Reads the Web.sitemap file and is used for navigation. This data source was shown previously in the chapter. |
| SqlDataSource | Makes use of either a DataReader or a DataSet. These types are explained in Chapter 32, “Core ADO.NET.” |
| XmlDataSource | Used to access XML data, either from a file or an XML object. XML manipulation is explained in Chapter 34, “Manipulating XML.” |