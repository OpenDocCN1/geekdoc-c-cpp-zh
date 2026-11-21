
## Exercise 9-3 Enhance the Future Value application

This exercise will guide you through the process of enhancing the Future Value application so it uses an IsDecimal method like the one presented in figure 9-8.

## Open the Future Value application

- 1. Open the application that’s in the C:\C# 2012\Chapter 09\FutureValue directory.

## Add the code that provides for formatted entries

- 2. Modify the IsDecimal method so it checks that the string value in a text box only contains numbers and numeric formatting characters (dollar signs, percent signs, commas, and spaces). If you need help, refer to figure 9-8.
- 3. Modify the IsDecimal method so it only allows one decimal point. Then, test that enhancement.
- 4. Modify the IsInt32 method so it works like the IsDecimal method, but doesn’t allow a decimal point.
- 5. Add a Strip method that strips numeric formatting characters (dollar signs, percent signs, commas, and spaces) from a string.
- 6. Modify the btnCalculate_Click and IsWithinRange methods so they use the Strip method to strip invalid characters from the user entries before they’re converted to the appropriate numeric format.
- 7. Modify the btnCalculate_Click method so it catches an overflow exception and displays an appropriate error message.
- 8. Test the application by entering numeric values that contain formatting characters.

## Add code to format the displayed values

- 9. Add statements to the btnCalculate_Click method that format the values that are displayed in each text box like this:

![](img/02fb839fef7d0d6dbcc9389ed7c298da_297_0.png)

- 10. Test the application to make sure it works correctly. Then, close the application.

## 10 More skills for working with Windows forms and controls

In previous chapters, you learned how to work with a project that uses a single form that contains labels, text boxes, and buttons. In this chapter, you'll learn how to use some other common controls, such as combo boxes and check boxes, and you'll learn some basic skills for working with two or more forms in the same project. When you're done, you'll be able to develop a project that contains multiple forms and uses any of the controls presented in this chapter.

| Topic | Page |
|-------|------|
| How to work with controls | 280 |
| Five more types of controls | 280 |
| How to work with combo boxes and list boxes | 282 |
| How to work with check boxes and radio buttons | 286 |
| How to work with group boxes | 286 |
| How to use Tab Order view to set the tab order | 288 |
| How to get the information you need for using a control | 290 |
| How to work with multi-form projects | 292 |
| How to add a form to a project | 292 |
| The code that's generated for a new form | 294 |
| How to rename a form | 296 |
| How to display the first form of an application | 298 |
| How to display a form as a dialog box | 300 |
| How to pass data between a form and a class dialog box | 302 |
| How to use the MessageBox class | 304 |
| How to display a dialog box and get the user response | 304 |
| How to use the FormClosing event | 306 |
| The Payment application | 308 |
| The operation | 308 |
| The property settings | 310 |
| The code for the Customer form | 310 |
| The code for the Payment form | 314 |
| Perspective | 318 |

## How to work with controls

Although you'll use label, text box, and button controls on almost every form you develop, their functionality is limited. As a result, you need to know how to use some of the other controls provided by the .NET Framework. In particular, you need to learn how to use the five controls presented in the topics that follow.

### Five more types of controls

Figure 10-1 shows a form that contains two combo boxes, one list box, one group box, two radio buttons, and a check box. Although you've undoubtedly used these controls when working with Windows programs, take a moment to consider these controls from a programmer's point of view.

You can use a combo box to let the user select one item from a list of items. That reduces the amount of typing that's required by the user, and it reduces the chance that the user will enter invalid or inaccurate data. As you'll see in the next figure, you can also create combo boxes that let the user enter text that doesn't appear in the list.

Like a combo box, a list box lets the user select an item from a list of items. However, the list portion of a list box is always visible. In contrast, the list portion of a combo box is typically hidden until the user clicks the arrow at the right side of the control. The user can also select two or more items from a list box, but can only select a single item from a combo box.

Radio buttons provide a way to let the user select one item from a group of items. To create a group of radio buttons, you can place two or more radio buttons within a group box. Then, when the user selects one radio button, all the other radio buttons in the group are automatically deselected. Since the user can only select one radio button within each group, these buttons present mutually exclusive choices.

Check boxes provide a way to present the user with choices that are not mutually exclusive. That means that if the user checks or unchecks one check box, it doesn't affect the other check boxes on the form.

## A form with five more types of controls

![](img/02fb839fef7d0d6dbcc9389ed7c298da_300_0.png)

### Description

- A combo box lets the user select one option from a drop-down list of items. A combo box can also let the user enter text into the text box portion of the combo box.
- A list box lets the user select one or more options from a list of items. If a list box contains more items than can be displayed at one time, a vertical scroll bar is added automatically.
- Radio buttons let the user select one option from a group of options.
- A group box can group related controls. For example, it’s common to place related radio buttons within a group box. Then, the user can only select one of the radio buttons in the group.
- A check box lets the user select or deselect an option.

Figure 10-1 Five more types of controls

## How to work with combo boxes and list boxes

Figure 10-2 shows the properties, methods, and events that you’re likely to use as you work with combo boxes and list boxes. To get the index of the item that the user selects, for example, you use the SelectedIndex property. To get the selected item itself, you use the SelectedItem property. And to get a string that represents the selected item, you use the Text property. You’ll see coding examples that use these properties in the next figure.

One property that applies only to a combo box is the DropDownStyle property. The default is DropDown, which means that the user can either click on the drop-down arrow at the right side of the combo box to display the drop-down list or enter a value directly into the text portion of the combo box. Note that if the user enters a value, that value doesn’t have to appear in the list.

If you want to restrict user entries to just the values in the list, you can set the DropDownStyle property to DropDownList. Then, the user can only select a value from the list or enter the first character of a value in the list to select it.

One property that applies only to a list box is the SelectionMode property. The default is One, which means that the user can only select one item from the list box. However, you can let the user select multiple items by setting this property to MultiSimple or MultiExtended. If you set it to MultiSimple, the user can only select multiple entries by clicking on them. If you set it to MultiExtended, the user can hold down the Ctrl and Shift keys to select non-adjacent and adjacent items. This works just as it does for any standard Windows application. By the way, you can also set this property to None, in which case the user can’t select an entry. You might use this setting if you just want to display items.

If you allow the user to select multiple items from a list box, you can use the SelectedIndices property to return a collection of the selected indexes, and you can use the SelectedItems property to return a collection of selected items. Or, you can use the SelectedIndex and SelectedItem properties to return the first index or item in the collection of selected items.

When you work with the items in a list box or combo box, you should realize that you’re actually working with the items in a collection. To refer to this collection, you use the Items property of the control. Then, you can use an index to refer to any item in the collection. Or, you can use properties and methods that the .NET Framework provides for working with collections. The most common properties and methods are summarized in this figure.

The most common event for working with combo boxes and list boxes is the SelectedIndexChanged event. This event occurs when the value of the SelectedIndex property changes, which happens when the user selects a different item from the list. For a combo box, you can also use the TextChanged event to detect when the user enters a value into the text portion of the control. Keep in mind, though, that this event will occur each time a single character is added, changed, or deleted.
