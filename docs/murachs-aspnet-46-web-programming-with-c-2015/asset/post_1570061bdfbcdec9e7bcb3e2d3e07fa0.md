
## The Future Value form in Split view after an img element has been added

![](img/5cb033197cf93d63092d2de16fc45438_66_0.png)

## How to add HTML elements to a form

- Enter the code for the element in Source view. As you work, Visual Studio’s IntelliSense will help you enter snippets, tags, attributes, etc. To add a snippet, press the Tab key twice.
- To insert a snippet for an HTML element in Source view without using IntelliSense, move the insertion point to where you want the snippet. Then, right-click, select Insert Snippet, select HTML, and select the element that you want inserted.

## Two ways to add an img element to a form

- Insert a snippet for the element. That includes the src and alt attributes, but you have to add the values.
- Drag the image from the Solution Explorer to the Designer. This inserts an img element with a valid src attribute. In Design view, the Accessibility Properties dialog box is also displayed.

## How to add and remove comments

- To add a comment at the insertion point, click the Comment button in the HTML Source Editing toolbar, or press Ctrl+K and then Ctrl+C. If you select lines of code before you do this, the lines will be commented out.
- To remove a comment, move the insertion point into it and click the Uncomment button, or press Ctrl+K and then Ctrl+U. If you select lines of code that have been commented out before you do this, they will be uncommented.

## How to synchronize the views when you're working in Split view

- Save the file or click on the message that’s displayed between the views.

## How to add a table to a form

By default, forms use _flow layout_. This means that the text and controls you add to a form are positioned from left to right and from top to bottom. Because of that, the position of the controls can change when the form is displayed depending on the size of the browser window and the resolution of the display.

Usually, though, you will want more control than flow layout provides. One way to get that control is to use a table, which you’ll learn about now. Another way is to use CSS, which you’ll learn about in the next chapter.

Figure 2-8 shows how to add a table to a form in Design view. In this case, a table of six rows and two columns has already been added to the form, but the Insert Table dialog box is displayed to show what the settings are for that table. Usually, you can keep the dialog box entries that simple, because you can easily adjust the table once it’s on the form.

The easiest way to resize a row or column is to drag it by its border. To change the width of a column, drag it by its right border. To change the height of a row, drag it by its bottom border. You can also change the height and width of the entire table by selecting the table and then dragging it by its handles.

You can also format a table in Design view by selecting one or more rows or columns and then using the commands in the Table menu or the shortcut menu that’s displayed when you right-click the selection. These commands let you add, delete, or resize rows or columns. They also let you merge the cells in a row or column. If, for example, you want a control in one row to span two columns, you can merge the cells in that row.

Note that when you make some of these changes, Visual Studio adds classes to the HTML elements as well as a style element in the head section of the form that contains the rule sets for the classes. You’ll see this when you review the aspx code for the Future Value form.

## How to add text to the cells of a table

In figure 2-8, you can see that text has been entered into the cells in the first four rows of the first column of the table. To do that, you just type the text into the cells. Then, you can format the text by selecting it and using the controls in the Formatting toolbar or the commands in the Format menu. If, for example, you want to bold the four text entries, you can select the four cells that contain the text and click on the Bold button in the Formatting toolbar.

## The Future Value form with a table that has been inserted into it

![](img/5cb033197cf93d63092d2de16fc45438_68_0.png)

## How to add a table to a form

- Use the Table→Insert Table command to display the Insert Table dialog box. Then, set the number of rows and columns that you want in the table, set any other options that you want, and click OK.

## How to format a table after it has been added to a form

- To resize a row, drag it by its bottom border. To resize a column, drag it by its right border. To resize the entire table, select the table and then drag one of its handles.
- To select rows, columns, or cells, drag the mouse over them or hold the Ctrl key down as you click on the cells. To add, delete, size, or merge selected rows or columns, use the commands in the Table menu or the shortcut menu.

## How to add text to a table and format it

- To add text to a table, type the text into the cells of the table.
- To format the text, select it and use the controls in the Formatting toolbar or the commands in the Format menu.

## Description

- To control the alignment of the text and controls on a web form, you can use tables.
- Some of the formatting that you apply to tables, rows, and columns is saved in CSS rule sets in a style element in the head section of the HTML. You’ll learn more about CSS in the next chapter.

## How to add web server controls to a form

Figure 2-9 shows how to add web server controls to a form. To do that, you can just drag a control from the Standard group of the Toolbox and drop it on the form. Or, you can move the cursor to where you want a control inserted and then double-click on the control in the Toolbox. This works whether you're placing a control within a cell of a table or outside of a table, and whether you're in Source view or Design view.

Here again, you can add a web server control to a form by inserting a snippet. But this time, after you select the Insert Snippet command, you select ASP.NET and then the server control that you want to add.

Once you've added the controls to the form, you can resize them in Design view by dragging the handles on their sides. If the controls are in a table, you may also want to resize the columns or rows of the table. But keep in mind that you can resize a cell as well as the control within a cell, and sometimes you have to do both to get the formatting the way you want it.

## How to set the properties of the controls

After you have placed the controls on a form, you need to set each control's properties so the control looks and works the way you want it to. To set those properties, you can work in the Properties window as shown in this figure. To display the properties for a control, just click on it in Design or Source view.

In the Properties window, you select a property by clicking it. Then, a brief description of that property is displayed at the bottom of the window. To change a property setting, you change the entry to the right of the property name by typing a new value or choosing a new value from a drop-down list. In some cases, a button with an ellipsis (...) will appear when you click on a property. Then, you can click the button to display a dialog box that sets the property.

Some properties are displayed in groups. In that case, a + symbol appears next to the group name. To expand the properties in the group, just click the + symbol, which then changes to a – symbol.

To display properties alphabetically or by category, you can click the appropriate button at the top of the Properties window. At first, you may want to display the properties by category so you can see what the different properties do. Once you become more familiar with the properties, though, you may be able to find the ones you're looking for faster if you display them alphabetically.

Another way to set properties for some controls is to use the control's smart tag menu. In this figure, for example, you can see the smart tag menu for the drop-down list. Because smart tag menus help you set common properties, they're displayed automatically when you drag a control to a form in Design view. Later, you can display the smart tag menu of a control by hovering the mouse pointer over it until its smart tag appears and then clicking on that tag.

As you work with properties, you'll find that many are set the way you want by default. In addition, some properties such as Height and Width are set as you size and position the controls in Design view. As a result, you usually only need to change a few properties for each control.
