
## Perspective

The GridView control is ideal for any application that displays a list of items retrieved from a database, and nearly all applications have that need. It's also good for displaying search results and for maintaining tables that consist of just a few columns. In the next chapter, you'll build on your knowledge of the GridView control by learning how to use it with the FormView and DetailsView controls.

## Terms

| paging | edit mode |
|---|---|
| command field | template field |

## Summary

- The GridView control displays data from a data source in a row and column format. The data is rendered as an HTML table.
- By default, the GridView control displays one column for each column in the data source, but you can change those fields and add other types of fields to the control, like button, command, and hyperlink fields. Then, you can use style elements to format the fields.
- By default, the GridView control lets the users sort the rows based on the data in the columns. However, you do have to enable this feature and remove the sort expressions from those columns for which you don't want to allow sorting.
- To enable paging for a GridView control, you just need to set one attribute for the control. Then, you can customize the paging by adding a PagerSettings element to the aspx code for the control.
- Command fields are used to add buttons to a GridView control that let the users edit, delete, or select data without requiring any C# code. To insert data, you have to use input controls such as text boxes and a button that users can click to start the insert operation. Then, the event handler for the click event of that button adds the data to the data source that the GridView control is bound to.
- Although the GridView control provides many features automatically, you have to write C# code for handling such things as data validation, database exceptions, and concurrency errors. To do that, you can use the events that are raised by a GridView control, like the RowUpdating and RowUpdated events.
- A template field provides one or more templates for rendering a column. These fields can contain standard server controls, binding expressions, and validation controls. One common use of template fields is to provide the validation controls that validate the data in an editable GridView control.

## Exercise 14-1 Create a Customer List application

In this exercise, you'll develop a page that displays customers in a GridView control that includes sorting and paging. When you're done, the page should look like this:

![](img/5851b0288f4f8850a77a096ee3768af3_500_0.png)

## Create the GridView control and the SQL data source

- 1. Open the Ex14CustomerList application in the aspnet45_cs directory. This application contains the starting page and the database, image, and style sheet used by the page.
- 2. Add a GridView control to the form and change its name to grdCustomers. Then, create a data source for the control that retrieves the LastName, FirstName, State, and City columns from the Customers table sorted by LastName.
- 3. Use the AutoFormat dialog box to apply the Simple scheme to the control.
- 4. Use the Fields dialog box to left-align the header for each field and to set the column widths to 175, 150, 75, and 150 respectively.
- 5. Run the application to see how it looks. Notice that all the customers are displayed on a single page.

## Add paging to the GridView control

- 6. Display the smart tag menu for the GridView control and check the Enable Paging option.
- 7. Set the Mode property in the PagerSettings group for the GridView control to NextPreviousFirstLast. In addition, set the BackColor property in the PagerStyle group so the background color of the pager area is the same as the background color of the header.
- 8. Run the application again, and use the paging controls to display different pages.

## Add sorting to the GridView control

- 9. Display the smart tag menu for the GridView control and check the Enable Sorting option.
- 10. Remove the sort expressions from the FirstName and City fields, and set the sort expression for the State field so it sorts by city within state.
- 11. Run the application, and click the State heading. The rows should be sorted by city in ascending sequence within state in ascending sequence. Notice that the color of the sorted column changes.
- 12. Click the State heading again. This time, the rows should be sorted by city in descending sequence within state in ascending sequence, and the column should be displayed in a different color.
- 13. Close the browser, and delete the four Sorted style elements that were added to the GridView control when you applied the scheme. You can also delete any other style elements that aren't used by this application if you'd like.
- 14. Run the application one more time, and click the State heading. This time, the formatting shouldn't change. Continue experimenting if you want, and then close the browser.

## How to use the DetailsView and FormView controls

In this chapter, you'll learn how to use the DetailsView and FormView controls. Although both of these controls are designed to work with the GridView control to display the details of the item selected in that control, they can also be used on their own or in combination with other types of list controls such as drop-down lists or list boxes.

- How to use the DetailsView control....................482
- An introduction to the DetailsView control ............482
- Attributes and child elements for the DetailsView control ............484
- How to define the fields in a DetailsView control....................484
- How to enable paging....................486
- How to create a Master/Detail page....................488
- How to update the data in a DetailsView control ............490
- An introduction to command buttons....................490
- How to add command buttons....................492
- How to use events raised by the DetailsView control....................494
- How to create template fields....................496
- The Product Maintenance application ............498
- The operation of the application....................498
- The aspx file....................498
- The code-behind file....................504
- How to use the FormView control....................506
- An introduction to the FormView control ............506
- How to work with the item template....................508
- How to work with the EditItem and InsertItem templates ............510
- A Shopping Cart application that uses a FormView control ............512
- The operation of the application....................512
- The aspx file for the Order page....................514
- The code-behind file for the Order page ............514
- Perspective ............................................518

## How to use the DetailsView control

The following topics present the basics of working with the DetailsView control. However, much of what you'll learn in these topics applies to the FormView control as well.

### An introduction to the DetailsView control

As figure 15-1 shows, the DetailsView control is designed to display the data for a single item of a data source. To use this control effectively, you must provide some way for the user to select which data item to display. The most common way to do that is to use the DetailsView control in combination with another control such as a GridView control or a drop-down list. At the top of this figure, you can see how the DetailsView control works with a drop-down list, and you'll see how it works with a GridView control later in this chapter.

Alternatively, you can enable paging for the DetailsView control. Then, a row of paging controls appears at the bottom of the DetailsView control, and the user can select a data item using those controls. You'll learn how this works in figure 15-3.

As the code example in this figure shows, you use the DataSourceID attribute to specify the data source that a DetailsView control should be bound to. Then, the Fields element contains a set of child elements that define the individual fields to be displayed by the DetailsView control. This is similar to the way the Columns element for a GridView control works.

A DetailsView control can be displayed in one of three modes. In ReadOnly mode, the data for the current data source row is displayed but can't be modified. In Edit mode, the user can modify the data for the current row. And in Insert mode, the user can enter data that will be inserted into the data source as a new row.
