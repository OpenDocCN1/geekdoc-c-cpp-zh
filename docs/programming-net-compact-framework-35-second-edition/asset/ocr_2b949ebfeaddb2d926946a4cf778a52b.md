Either variation is acceptable because the third parameter requires that we specify a string that contains the name of the data object column, and the ComboBox's ValueMember and DisplayMember are string properties that identify columns of the bound data object.

In Chapter 6, when we revisit data binding and work with data objects that do not have a concept of current row, we will go deeper into the subject of how to programmatically position bound controls to a specific row.

Because data binding results in the movement of data between the not-visible data object and the visible control, you may need to transform the data as it is being moved; that is, you may need to format or parse the data.

# 4.3.2 Formatting and Parsing

Simple data binding causes data to flow between a data object and a property of a control. This is not a problem if the data element, like the Text property, is a string. But durTaskActual is not a string; it is an integer, just as TaskStart is not a string but a date. What if we need to format this data as it moves from the data object into the control? In fact, we do need to format date fields, for we intend to save screen space by removing the time component before displaying the date. No 12/12/2003 11:45:30.001 dates for us.

We solve the problem of when and how to format bound data by responding to events. What you add to the BindingsCollection of a control is a Binding object, and Binding objects raise events. They raise a Format event as they are moving data into the target control, and they raise a Parse event as they are moving data back into the data object.

We need to handle the Format event in our application so that we can strip off the time component from our two date fields. We do not need to handle the Parse event because our formatted string, such as 02/05/2004, will convert back to a date without a problem. We never had an interest in the time portion anyway, so losing it is not a problem.

To simplify things, we write a short routine to do the data binding and formatting for each field, passing it a reference to the target TextBox and the target property name (which is always Text in our application) as parameters. We name our routine BindToTextbox. We also write an event handler, named Date_Format, for the Format event and use AddHandler to tie it to the Binding object's Format event. Listing 4.3 shows these two routines.