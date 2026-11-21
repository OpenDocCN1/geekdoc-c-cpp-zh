
The equivalent XAML markup for this control is as follows:

```
<ComboBox x:Name="title" HorizontalAlignment="Left" Margin="420,240,0,0" VerticalAlignment="Top" Width="100" FontSize="20"/>
```

You use a ComboBox control to display a list of values from which the user can select.

- 10. In the XAML pane, replace the definition of the ComboBox control and add four ComboBoxItem controls, as follows in bold:

```
<ComboBox x:Name="title" HorizontalAlignment="Left" Margin="420,240,0,0" VerticalAlignment="Top" Width="75" FontSize="20"/>
<ComboBoxItem Content="Mr"/>
<ComboBoxItem Content="Mrs"/>
<ComboBoxItem Content="Ms"/>
<ComboBoxItem Content="Miss"/>
</ComboBox>
```

The ComboBoxItem elements are displayed in a dropdown list when the app runs, and the user can select one of them.

There's one important syntactical point to notice in this code: the ComboBox markup has been split into an opening <ComboBox> tag and a closing </ComboBox> tag. You place the ComboBoxItem controls between these opening and closing tags.

> Note A ComboBox control can display simple elements such as a set of ComboBoxItem controls that display text, but it can also contain more complex elements such as buttons, checkboxes, and option buttons. If you're adding simple ComboBoxItem controls, it's probably easier to type the XAML markup by hand, but if you're adding more complex controls, the Object Collection Editor available in the Properties window can prove very useful. However, you should avoid trying to be too clever in a combo box; the best apps are those that provide the most intuitive UIs, and embedding complex controls in a combo box can be confusing to a user.

- 11. Add two more TextBox controls and two more TextBlock controls to the form. In the TextBox controls, the user will be able to enter an email address and a telephone number for the customer. The TextBlock controls provide the labels for the text boxes. Use the values in the following table to set the properties of the controls:

| Control | Property | Value |
|---|---|---|
| First TextBlock | HorizontalAlignment | Left |
| First TextBlock | Margin | 300, 390, 0, 0 |
| First TextBlock | TextWrapping | Wrap |
| First TextBlock | Text | Email |
| First TextBlock | VerticalAlignment | Top |
| First TextBlock | FontSize | 20 |
| First TextBox | x:Name | email |
| First TextBox | HorizontalAlignment | Left |
| First TextBox | Margin | 450,390,0,0 |
| First TextBox | TextWrapping | Wrap |
| First TextBox | Text | Leave Empty |
| First TextBox | VerticalAlignment | Top |
| First TextBox | Width | 400 |
| First TextBox | FontSize | 20 |
| Second TextBlock | HorizontalAlignment | Left |
| Second TextBlock | Margin | 300,540,0,0 |
| Second TextBlock | TextWrapping | Wrap |
| Second TextBlock | Text | Phone |
| Second TextBlock | VerticalAlignment | Top |
| Second TextBlock | FontSize | 20 |
| Second TextBox | x:Name | phone |
| Second TextBox | HorizontalAlignment | Left |
| Second TextBox | Margin | 450,540,0,0 |
| Second TextBox | TextWrapping | Wrap |
| Second TextBox | Text | Leave Empty |
| Second TextBox | VerticalAlignment | Top |
| Second TextBox | Width | 200 |
| Second TextBox | FontSize | 20 |

The XAML markup for these controls should look like this:

```
<TextBlock HorizontalAlignment="Left" Margin="300,390,0,0" TextWrapping="Wrap"
Text="Email" VerticalAlignment="Top" FontSize="20"/>
<TextBox x:Name="email" HorizontalAlignment="Left" Margin="450,390,0,0"
TextWrapping="Wrap" Text="" VerticalAlignment="Top" Width="400" FontSize="20"/>
<TextBlock HorizontalAlignment="Left" Margin="300,540,0,0" TextWrapping="Wrap"
Text="Phone" VerticalAlignment="Top" FontSize="20"/>
<TextBox x:Name="phone" HorizontalAlignment="Left" Margin="450,540,0,0"
TextWrapping="Wrap" Text="" VerticalAlignment="Top" Width="200" FontSize="20"/>
```

The completed form in the Design View window should look like the following image.

![](img/9e8943a8ec32fe260d556824a524bdf0_683_0.png)

- 12. On the Debug menu, select Start Debugging to build and run the app.

The app starts and displays the form. You can enter data into the form and select a title from the combo box, but you can't do much else yet. However, a much bigger problem is that, depending on the resolution of your screen, the form looks awful. (If the form looks fine, drag the right-hand edge to make it narrower.) The right side of the design has been cut off, much of the text has wrapped around, and the Last Name text box has been truncated.

![](img/9e8943a8ec32fe260d556824a524bdf0_683_1.png)

- 13. Select and drag the right side of the window to expand the display so that the text and controls are displayed as they appeared in the Design View window in Visual Studio. This is the optimal size of the form as it was designed.

- 14. Resize the window displaying the Customers app to its minimum width. This time, much of the form disappears. Some of the TextBlock content wraps, but the form is clearly not usable in this view.

- 15. Return to Visual Studio, and on the **Debug** menu, select **Stop Debugging.**

That was a salutary lesson in being careful about how you lay out an app. Although the app looked fine when it ran in a window that was the same size as the Design View, as soon as you resized the window to a narrower view, it became less useful (or even completely useless). Additionally, the app assumes that the user will be viewing the screen on a device in the landscape orientation. If you temporarily switch the Design View window to the 12" Tablet form factor and select the Portrait orientation button, you can see what the form would look like if the user ran the app on a tablet that supports different orientations and rotated the device to switch to portrait mode. (Don’t forget to switch back to the 13.3" Desktop form factor afterward.)

The issue is that the layout technique shown so far does not scale and adapt to different form factors and orientations. Fortunately, you can use the properties of the Grid control and another feature called the Visual State Manager to solve these problems.

## Implementing a tabular layout by using a Grid control

You can use the Grid control to implement a tabular layout. A Grid control contains rows and columns, and you can specify which rows and columns other controls should be placed in.

The beauty of the Grid control is that you can specify the sizes of the rows and columns that it contains as relative values. That way, if the grid shrinks or grows to adapt itself to the different form factors and orientations that users might switch to, the rows and columns can shrink and grow in proportion to the grid. The intersection of a row and a column in a grid defines a cell, and if you position controls in cells, they will move as the rows and columns shrink and grow. Therefore, the key to implementing a scalable UI is to break it down into a collection of cells and place related elements in the same cell. A cell can even contain another grid, giving you the ability to fine-tune the exact positioning of each element.

If you consider the Customers app, you can see that the UI breaks down into two main areas: a heading containing the title and the body containing the customers’ details. Allowing for some spacing between these areas and a margin at the bottom of the form, you can assign relative sizes to each of these areas, as shown in the following diagram.

| | ID | Title | First Name | Last Name |
|---|---|---|---|---|
| | | | | |
| Email | | | | |
| Phone | | | | |

The diagram shows only rough approximations, but the row for the heading is twice as high as the row for the spacer below it. The row for the body is 10 times as high as the spacer, and the bottom margin is twice the height of the spacer.

To hold the elements in each area, you can define a grid with four rows and place the appropriate items in each row. However, the body of the form can be described by another, more complex grid, as shown in the following diagram:

| | ID | | Title | | First Name | | Last Name | | y |
|---|---|---|---|---|---|---|---|---|---|---|
| | [ ] | | [ ] | | [ ] | | [ ] | | y |
| | | | | | | | | | 2y |
| Email | | [ ] | | | | | | | y |
| | | | | | | | | | 2y |
| Phone | | [ ] | | | | | | | y |
| | | | | | | | | | 4y |
| z | z | z | | 2z | | 2z | z | | |

Again, the height of each row is specified in relative terms, as is the width of each column. Also, you can clearly see that the TextBox elements for Email and Phone do not quite fit this grid pattern.
