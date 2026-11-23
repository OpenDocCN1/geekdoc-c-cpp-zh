
![](img/4b094f2fedf2a850ca45ab75a3c83389_453_0.png)

## FIGURE 14-9

> NOTE
> Weighted proportion is a similar concept to specifying a percentage of the space available (compared to other columns). After fixed and auto-sized columns/rows have been allocated space, columns/rows with weighted proportions will divide up the remaining available space. This division will be equal, unless you prefix the asterisk with a numeric multiplier. For example, say you have a grid with a width of 1000 (pixels) and two columns. If both have * as their specified width, they each will have a width of 500 pixels. However, if one has a width of *, and the other has a width of 3*, then the 1000 pixels will divide into 250 pixel “chunks,” with one chunk allocated to the first column (thus having a width of 250 pixels), and three chunks allocated to the second column (thus having a width of 750 pixels).

To delete a row or column, click the row or column, and drag it outside of the grid area. It will be removed, and the controls in the surrounding cells will be updated accordingly.

NOTE

When you create a control by dragging and dropping it on a grid cell, remember to “dock” it to the left and top edges of the grid cell (by dragging it until it snaps into that position). Otherwise a margin will be defined on the control to position it within the grid cell, which is probably not the behavior you want.

For developers the idea of Edit and Continue is that you can make changes to code while the application is being debugged and those changes will immediately be incorporated into the current execution. When that idea is applied to XAML, you have the ability to make changes to the XAML code for a page while the application is running and to have those changes immediately appear on the page. When your application is running, a small toolbar, known as the Runtime Visual Tools, appears at the middle top, as shown in Figure 14-10.

![](img/4b094f2fedf2a850ca45ab75a3c83389_454_0.png)

## FIGURE 14-10

To modify a particular element, click on the Enable Selection icon (the second from the left) and then select the element to be modified. At this point, changes you make to the XAML will be reflected in the application in real-time. If you want to find the element in question, you can click on the Go To Live Visual Tree icon (the left-most icon). That will open the Live Visual Tree window (Figure 14-11). From there, if you right-click on the element, you can select View Source to get to the actual XAML markup.

![](img/4b094f2fedf2a850ca45ab75a3c83389_455_0.png)

## FIGURE 14-11

## The Properties Tool Window

When you've placed a control on your form, you don't have to return to the XAML editor to set its property values and assign event handlers. Like Windows Forms, WPF has a Properties window; although there are quite a few differences in WPF's implementation, as shown in Figure 14-12.

![](img/4b094f2fedf2a850ca45ab75a3c83389_456_0.png)

## FIGURE 14-12

The Properties tool window for Windows Forms development allows you to select a control to set the properties via a drop-down control selector above the properties/events list. However, this drop-down is missing in WPF's Properties window. Instead, you must select the control on the designer, via the Document Outline tool window, or by placing the cursor within the definition of a control in XAML view.

> NOTE
>
> The Properties window can be used while working in both the XAML editor and the designer. However, if you want to use it from the XAML editor, the designer must have been loaded (you may need to switch to designer view and back if you have opened the file straight into the XAML editor), and if you have invalid XAML you may find you need to fix the errors first.

The Name property for the control is not within the property list but has a dedicated TextBox above the property list. If the control doesn’t already have a name, it assigns the value to its Name property (rather than x:Name). However, if the x:Name attribute is defined on the control element and you update its name from the Properties window, it continues to use and update that attribute.

Controls can have many properties or events, and navigating through the properties/events lists in Windows Forms to find the one you are after can be a chore. To make finding a specific property easier for developers, the WPF Properties window has a search function that dynamically filters the properties list based on what you type into the TextBox. Your search string doesn’t need to be the start of the property/event name, but retains the property/event in the list if any part of its name contains the search string. Unfortunately, this search function doesn’t support camel-case searching.

The property list in the WPF designer (like for Windows Forms) can be displayed in either Category or alphabetical (Name) order. None of the properties that are objects (such as Margin) can be expanded to show/edit their properties (which they do for Windows Forms). However, if the list displays in the Category order, you can observe a unique feature of WPF’s property window: category editors. For example, if you select a Button control and browse down to the Text category, you find that it has a special editor for the properties in the Text category to make setting these values a better experience, as shown in Figure 14-13.

![](img/4b094f2fedf2a850ca45ab75a3c83389_458_0.png)

## FIGURE 14-13

You may have noticed that each property name has a small square to its right. This is a feature called *property markers*. A property marker indicates what the source for that property's value is. Placing your mouse cursor over a square shows a tooltip describing what it means. The icon changes based on where the value is to be sourced from. Figure 14-14 demonstrates some of these various icons, which are described here:

- A gray square indicates that the property has no value assigned to it and will use its default value.
- A black square indicates that the property has a local value assigned to it (that is, has been given a specific value).
- A yellow square indicates that the property has a data binding expression assigned to it. (Data binding is discussed later in the section “Data Binding Features.”)
- A green square indicates that the property has a resource assigned to it.
- A purple square indicates that the property is inheriting its value from another control further up the hierarchy.

Clicking a property marker icon displays a pop-up menu providing some advanced options for assigning the value of that property, as shown in Figure 14-14.

![](img/4b094f2fedf2a850ca45ab75a3c83389_459_0.png)

## FIGURE 14-14

The Create Data Binding option provides a pop-up editor to select various binding options to create a data binding expression for that value. WPF supports numerous binding options, and these and this window are described further in the next section.

The Custom Expression allows you to directly edit the binding expression that you would like to use for the property.

The Reset option is available if there is a specific value provided for a property through data binding, resource assignment, or local values. When Reset is clicked, all of the binding for this property is removed and the value reverts to its default.

The Convert to Local Value takes the current value of the property and assigns it in the control's attribute directly. It is not set up as a reusable resource, nor is the value changeable through any data. It is just a static value defined through an attribute.

The first two Resource options, Local Resource and System Resource, enable you to select a resource that you've created (or is defined by WPF) and assign it as the value of the selected property. Selecting one of the options causes the available choices to appear in a fly-away menu.

Resources are essentially reusable objects and values, similar in concept to constants in code. The resources are all the resources available to this property (that is, within scope and of the same type), grouped by their resource dictionary. Along with the menus, you can see the resources grouped at the bottom of the category. Figure 14-15 shows a resource of the same type as this property (RedBrushKey that is defined within the current XAML file (under the Local grouping) along with the system-defined resources that meet the same criteria. (That is, they have the same type.) Because this is a property of type SolidColorBrush, the window displays all the color brush resources predefined in WPF for you to choose from.
