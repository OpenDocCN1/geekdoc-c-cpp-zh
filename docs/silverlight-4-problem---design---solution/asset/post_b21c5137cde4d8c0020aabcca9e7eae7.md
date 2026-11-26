
Another image-uploading issue you need to consider is what file types you should support for the upload operation. The Silverlight Image control supports a wide range of image types but does not support .gif files. This being the case, you should probably allow for any type of image other than .gif. Because gif files are still used quite frequently, you should let the user know that this image type is not supported before prompting to search their hard drive for images to upload only to find out that FitnessTrackerPlus doesn't support this image type.

Finally, after coming to those decisions, you need to consider one more thing — where should the uploaded images actually reside on the web server? The easiest thing to do here is just proceed with creating a directory on the server called UserImages and place all images in that directory. Because the directory will need to have write access enabled, you should place the UserImages directory under the App_Data directory in the ASP.NET project. That should take care of the business logic related to the uploading and storage of user images. Of course, there are about a million and one variations on this and any one of them would be valid. When developing your own sites, you will no doubt need to come up with a variation on this scheme that best suits your own design goals. For FitnessTrackerPlus, however, the proposed scheme will work just right.

## User Interface Code Behind

In the code behind for the measurement log page, you can count on several event handlers to be required. First, when the page is finished loading, you should get a list of valid measurement log entry dates and update the GlobalCalendar day styles to reflect valid entry dates just as you did in the previous two log pages. Next, in the page load event, all measurement log entries for the selected date should be retrieved from the MeasurementService and displayed in the DataGrid control. Remember, however, that you shouldn't use the current date when retrieving these entries. Instead, you should make use of the Globals.SelectedDate variable. Users could have already made a date selection on one of the other two log pages and when they switch between the various log pages, they will most likely still expect to see entries related to the last date that was selected. Once you have the measurement log entries loaded, you then need to retrieve all of the available measurements that can be recorded. You should have a ComboBox control to hold the list of measurements and the ComboBox should be bound to the list of retrieved measurements. The MeasurementService should already have a query method that not only retrieves the default measurements but also any custom measurements that may have been created by the user.

Once the page is loaded, it's time to plan the necessary event handlers that will be required for users to create new log entries. You should have a SelectionChanged event handler for the measurements ComboBox that creates a new log entry in the database. The DataGrid should have the appropriate data binding set up so that newly created entries automatically appear in the list.

Next up is supporting the creation of new custom measurements. By now you should be pretty familiar with how custom entries are handled in FitnessTrackerPlus. You will need a new custom measurement control that allows the user to create a new custom measurement. This new control should also let the user either select from one of the existing units of measure already in the database, or just enter the name of a new custom unit to be created along with the measurement. Once the user is finished entering the details of the custom measurement, the code should create a new entry in the measurements table, create a new entry in the measurement_units table if needed, and finally, add a record to the measurements_units join table. After all of this is complete, the control should fire a custom event that the measurement log page can use to create a new log entry using the newly created custom measurement. This mechanism seemed to work well for both the food and exercise log pages so there is no compelling reason to change this custom entry mechanism now.

Updating existing log entries should be as simple as making use of the edit functionality of the DataGrid control as you have done before. Users should be able to change the value as well as the unit of measure when the selected row is in edit mode. The unit of measure editing template should make use of a ComboBox control containing all of the units of measure that have been associated with the selected measurement in the measurements_units join table. This will require the use of another custom LoadOptions object being set in the DataContext of the MeasurementService.

The next area of the code behind that needs to be designed is the handling of the required calculator control. If a user selects the BMI measurement, you will need to override the appearance of the TextBlock control in the measurement name column of the DataGrid. By default, the entry will appear as a TextBlock control, but you should handle the LoadingRow event of the DataGrid and swap it for a HyperlinkButton, which, when clicked, will display the appropriate calculator control.

Finally, you should expect to have all of the same DataGrid event handlers that were required by the food and exercise log pages as well. This means that you should have handlers for selecting all rows in the DataGrid using a custom CheckBox column header style. You should also have logic that will delete all of the selected entries from the database.

## Calculator Controls

Certain measurements that users need to log require more than just a simple trip to the scale or pulling out the old measuring tape. A measurement such as BMI is a result of some basic calculations using a few simple parameters. For the most part, this calculation is easily found on the Web, but it would be nice if users didn't have to leave FitnessTrackerPlus in order to figure out how to calculate this value. Remember that anytime your users need to leave your site to find functionality that you could have easily provided yourself, you run the risk of them finding your competitor's web site and staying there permanently. If you add this measurement type to their measurement log, you need to provide them with an easy-to-use calculator control so they can enter the required parameters and calculate the necessary values. This control should also have a mechanism in place to automatically update the selected measurement value to reflect the calculation result. Because this first release of FitnessTrackerPlus has only one default measurement that requires this functionality, you could easily have handled this scenario with a special case using an if statement like the following:

```
if ( selected == "BMI" ) {
    ShowCalculatorBMI();
}
```

This solution, however, is not very robust and you would have to continue adding cases to the previous if statement should you decide to provide additional calculator controls in a future release. A better solution is to implement a plug-in type system where new calculator implementations can easily be added to the application. This first requires that you add a new table to the database to hold records for each potential calculator control that you will be implementing. This table will be called measurement_calculators, as shown in Table 7-6.

### TABLE 7-6: measurement_calculators

| COLUMN NAME | TYPE | DESCRIPTION |
|---|---|---|
| id | int | Unique identity field for calculator |
| type_name | varchar(100) | Name of calculator class to instantiate |
| measurement_id | int | ID of associated measurement |

In order to support dynamic creation of the calculator controls as opposed to hard coding entries in the if statement, you would need to have a calculator entry in this table tied to a specific measurement. For example, the BMI measurement might have the following row in the table:

```
id = 1, type_name = BodyMassIndexCalculator, measurement_id = 8
```

The type_name in this case refers to the UserControl type that you need to dynamically create. By setting up the appropriate LoadOptions when retrieving measurement log entries, you can ensure that if a given measurement has an associated calculator entry, then the calculator entity information will be loaded and available in the code behind for the measurement log page. Basically, what this means is that in the LoadingRow event handler for the DataGrid control, you could make use of the Activator class in Silverlight to dynamically create an instance of the calculator with the following line of code:

```
UserControl calc = Activator.CreateInstance(type_name) as UserControl;
```

You now have an instance of the calculator object that you can throw into a modal ChildWindow and display to the user. There is, however, one problem— you need to update the selected measurement log entry with the results of the calculator. This was the whole reason for providing the calculator in the first place. The previous line of code was simply casting the result of the CreateInstance method to a generic UserControl. You could just as easily cast the result to a BodyMassIndexCalculator object instead and have full access to the methods of the BodyMassIndexCalculator object like this:

```
BodyMassIndexCalculator calc = Activator.CreateInstance(type_name) as BodyMassIndexCalculator;
```

Assuming the BodyMassIndexCalculator object exposed some kind of GetValue method, you would then be able to easily update the measurement log entry in the DataGrid. There is, however, a problem with this type of solution as well. While you can easily cast the result of CreateInstance to a BodyMassIndexCalculator object, you would still need a custom if else statement in order to decide between the BodyMassIndexCalculator and an alternate calculator control. You are really no better off at this point; it’s back to the drawing board for a better solution. There is nothing inherently wrong with casting to the actual object type that is stored in the database, but it doesn’t remove the if else logic. To do this, you need to take this solution one step further, which requires interface-based programming. If, rather than casting directly to the class type specified in the database table, you cast to an interface, say IMeasurementCalculator, you don’t have to worry about special if else logic to determine which object type to create. Every calculator control would really just need a public CalculatorComplete event and custom event handler that the measurement log page can hook into in order to retrieve the calculated value. So for FitnessTrackerPlus, you use an interface-based approach to dynamically create the required calculator controls.
