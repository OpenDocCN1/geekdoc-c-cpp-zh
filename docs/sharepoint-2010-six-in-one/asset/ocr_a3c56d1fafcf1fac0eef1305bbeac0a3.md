+   > Read List
+   > Read Item

The last thing you'll need to do is to save your changes by clicking the Save icon (or by using the Save button that is accessible on the File tab of the Ribbon). Saving actually publishes your ECT to the BCS Metadata Store and makes it available for use.

# Create the StateProvince Entity

Creating a second External Content Type is much easier because the external system has already been defined. To create another ECT, navigate to External Content Types in the Site Objects navigation pane. Choose to create a new External Content Type from the Ribbon and enter a name of StateProvince as shown in Figure 11-29.

![](bbox=[0.12, 0.37, 0.62, 0.59])

FIGURE 11-29

Just as when you created the Sales Territory ECT, the next step is to create operations. Switch back to the Operations Design view and expand the Tables element and find the StateProvince table. Right-clicking the table enables you to define different types of operations. For this ECT you want only the ability to read the data, so you need to create the required two read operations individually.

First, right-click the table and choose New Read List Operation. When the Operation Configuration Wizard pops up, choose Next to display the Filter Parameters screen as shown in Figure 11-30. Choose Add Filter Parameter to add a new parameter. Here you want to create a filter that will allow you to select only states in the United States.

From the Data Source Element drop-down, select CountryRegionCode. Next to Filter, click the Click to Add hyperlink to configure the filter. Name the filter CountryRegionCode and check the Is Default checkbox. Then click OK. For the Default Value field, enter US. The resulting parameter configuration should look similar to Figure 11-31.