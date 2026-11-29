
## Coding a Custom Group Table

If alphabetic section list tables are the M. C. Eschers of the iPhone table world, with each section block precisely fitting into the negative spaces provided by other sections in the list, then freestanding group tables are the Marc Chagalls. Every bit is drawn as a freeform, handcrafted work of art.

It's relatively easy to code up all the tables you've seen so far in this chapter once you've mastered the knack. Perfecting group table coding (which developers usually call preferences table because that's the kind of table used in the Settings application) remains an illusion.

Building group tables in code is all about the collage—handcrafting a look, piece by piece. Creating a presentation like this in code involves a lot of detail work.

## Creating Grouped Preferences Tables

There's nothing special involved in terms of laying out a new UITableViewController for a preferences table. You allocate it. You initialize it with the grouped table style. That's pretty much the end of it. It's the data source and delegate methods that provide the challenge. Here are the methods you need to define:

- numberOfSectionsInTableView:—All preferences tables contain groups of items. Each group is visually contained in an edge-to-edge white background, contrasting with the gray background of the containing table. Return the number of groups you'll be defining as an integer.

- tableView:titleForHeaderInSection:—Add the title for each section into this optional method. Return an NSString with the requested section name.

- tableView:numberOfRowsInSection:—Each section may contain any number of cells. Have this method return an integer indicating the number of rows (that is, cells) for that group.

- tableView:heightForRowAtIndexPath:—Tables that use flexible row heights cost more in terms of computational intensity. If you need to use variable heights, implement this optional method to specify what those heights will be. Return the value by section and by row.

- tableView:cellForRowAtIndexPath:—This is the standard cell-for-row method you've seen throughout this chapter. What sets it apart is its implementation. Instead of using one kind of cell, you'll probably want to create different kinds of reusable cells (with different reuse tags) for each cell type. Make sure you manage your reuse queue carefully and use as many IB-integrated elements as possible.

- tableView:didSelectRowAtIndexPath:—You provide case-by-case reactions to cell selection in this optional delegate method, depending on the cell type selected.

### Note

The open-source llamasettings project at Google Code (http://llamasettings.googlecode.com) automatically produces grouped tables from property lists meant for iPhone settings bundles. It allows you to bring settings into your application without forcing your user to leave the app. The project can be freely added to commercial iOS SDK applications without licensing fees.

## Recipe: Building a Multiwheel Table

Sometimes you'd like your users to pick from long lists or from several lists simultaneously. This is where UIPickerView instances really excel. UIPickerView objects produce tables offering individually scrolling “wheels,” as shown in Figure 9-10. Users interact with one or more wheels to build their selection.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_423_0.png)

Figure 9-10 UIPickerView instances enable users to select from independently scrolling wheels.

These tables, although superficially similar to standard UITableView instances, use distinct data and delegate protocols:

- There is no UIPickerViewController class. UIPickerView instances act as subviews to other views. They are not intended to be the central focus of an application view. You can place a UIPickerView instance onto another view.

- Picker views use numbers, not objects. Components (that is, the wheels) are indexed by numbers and not by NSIndexPath instances. It’s a more informal class than UITableView.

You can supply either title strings or views via the data source. Picker views can handle both approaches.

## Creating the UIPickerView

When creating the picker, don’t forget to assign the delegate and data source. Without this support, you cannot add data to the view, define its features, or respond to selection changes. Your primary view controller should implement the UIPickerViewDelegate and UIPickerViewDataSource protocols.

## Data Source and Delegate Methods

Implement three key data source methods for your UIPickerView to make it function properly at a minimum level. These methods are as follows:

- numberOfComponentsInPickerView:—Return the number of columns, as an integer.

- pickerView:numberOfRowsInComponent:—Return the maximum number of rows per wheel, as an integer. The number of rows does not need to be identical. You can have one wheel with many rows and another with very few.

- pickerView:titleForRow:forComponent:or pickerView:viewForRow:forComponent:reusingView:—These methods specify the text or view used to label a row on a given component.

In addition to these data source methods, you might want to supply one further delegate method. This method responds to a user’s wheel selection:

- pickerView:didSelectRow:inComponent:—Add any application-specific behavior to this method. If needed, you can query pickerView to return the selectedRowInComponent: for any of the wheels in your view.

## Using Views with Pickers

Picker views use a basic view-reuse scheme, caching the views supplied to it for possible reuse. When the final parameter for the pickerView:viewForRow:forComponent:reusingView: method is not nil, you can reuse the passed view by updating its settings or contents. Check for the view and allocate a new one only if one has not been supplied.

The height need not match the actual view. Implement pickerView:rowHeightForComponent: to set the row height used by each component. Recipe 9-8 uses a row height of 120 points, providing plenty of room for each image and laying the groundwork for the illusion that the picker could be continuous rather than having a starting point and an ending point.

Notice a high number of components: 1 million. The reason for this high number lies in a desire to emulate real columns. Normally, picker views have a first element and a last, and that’s where they end. This recipe takes another approach, asking “What if the components were actual cylinders, so the last element were connected to the first?” To emulate this, the picker in this recipe uses a much higher number of components than any user will ever be able to access. It initializes the picker to the middle of that number by calling selectRow:inComponent:animated:. The image shown at each component “row” is derived by the modulo of the actual reported row and the number of individual elements to display (in this case, % 4). Although the code knows that the picker actually has 1 million rows per wheel, the user experience offers a cylindrical wheel of just four rows.

### Note

Pickers have traditionally been displayed in a different view from the referencing content. For example, date pickers are often presented in a new view when the user tapped on a date field. In iOS 7, Apple’s apps have begun to embed pickers within the content of the app, including in tables. Apple’s Human Interface Guidelines (HIG) now state that pickers should be inline with the content, without requiring the user to navigate to a different view. This is readily visible in the iOS 7 Calendar app.

## Recipe 9-8 Creating the Illusion of a Repeating Cylinder

```
- (NSInteger)numberOfComponentsInPickerView:
    (UIPickerView *)pickerView
{
    return 3; // three columns
}

- (NSInteger)pickerView:(UIPickerView *)pickerView
    numberOfRowsInComponent:(NSInteger)component
{
    return 1000000; // arbitrary and large
}

- (CGFloat)pickerView:(UIPickerView *)pickerView
    rowHeightForComponent:(NSInteger)component
{
    return 120.0f;
}

- (UIView *)pickerView:(UIPickerView *)pickerView
```
