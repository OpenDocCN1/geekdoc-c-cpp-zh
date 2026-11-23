
icons toggle the attribute list between displaying Properties and Events.

Three categories cover most of the properties that affect the overall look and feel of a form: Appearance, Layout, and Window Style. Many of the properties in these categories are also available on Windows controls.

## Appearance Properties

The Appearance category covers the colors, fonts, and form border style. Many Windows Forms applications leave most of these properties at their default values. The Text property is one that you typically change because it controls what displays in the form's caption bar.

If the form's purpose differs from the normal behavior, you may need a fixed-size window or a special border, as is commonly seen in tool windows. The FormBorderStyle property controls how this aspect of your form's appearance is handled.

## Layout Properties

In addition to the Size properties discussed earlier, the Layout category contains the MaximumSize and MinimumSize properties, which control how small or large a window can be resized to. The StartPosition and Location properties can be used to control where the form displays on the screen. You can use the WindowState property to initially display the form minimized, maximized, or normally according to its default size.

## Window Style Properties

The Window Style category includes properties that determine what is shown in the Windows Form's caption bar, including the maximize and minimize boxes, help button, and form icon. The ShowInTaskbar property determines whether the form is listed in the Windows taskbar. Other notable properties in this category include the TopMost property, which ensures that the form always appears on top of other windows, even when it does not have focus, and the Opacity property, which makes a form semi-transparent.

## FORM DESIGN PREFERENCES

You can modify some Visual Studio IDE settings that simplify your user interface design phase. In the Options dialog (as shown in Figure 13-4), two pages of preferences deal with the Windows Forms Designer.

![](img/4b094f2fedf2a850ca45ab75a3c83389_415_0.png)

## FIGURE 13-4

The main settings that affect your design are the layout settings. By default, Visual Studio 2017 uses a layout mode called SnapLines. Rather than position visible components on the form via an invisible grid, SnapLines helps you position them based on the context of surrounding controls and the form's own borders. You see how to use this mode in a moment, but if you prefer the older style of form design that originated in Visual Basic 6 and was used in the first two versions of Visual Studio .NET, you can change the LayoutMode property to SnapToGrid.

> NOTE
>
> The SnapToGrid layout mode is still used even if the LayoutMode is set to SnapLines. SnapLines becomes active only when you are positioning a control relative to another control. At other times, SnapToGrid will be active and allow you to position the control on the grid vertex.

You can use the `GridSize` property when positioning and sizing controls on the form. As you move controls around the form, they snap to specific points based on the values you enter here. Most of the time, you can find a grid of 8 × 8 (the default) too large for fine-tuning, so changing this to something such as 4 × 4 might be more appropriate.

> NOTE
>
> Both SnapToGrid and SnapLines are aids for designing user interfaces using the mouse. After the control has been roughly positioned, you can use the keyboard to fine-tune control positions by “nudging” the control with the arrow keys.

`ShowGrid` displays a network of dots on your form’s design surface when you’re in SnapToGrid mode, so you can more easily see where the controls will be positioned when you move them. You need to close the designer and reopen it to see any changes to this setting. Finally, setting the `SnapToGrid` property to False deactivates the layout aids while in SnapToGrid mode and results in pure free-form form design. While you’re looking at this page of options, you may want to change the Automatically Open Smart Tags value to False. The default setting of True pops open the smart tag task list associated with any control you add to the form, which can be distracting during your initial form design phase. Smart tags are discussed later in this chapter in the section titled “Smart Tag Tasks.” The other page of preferences that you can customize for the Windows Forms Designer is the Data UI Customization section (see Figure 13-5). This is used to automatically bind various controls to data types when connecting to a database.

![](img/4b094f2fedf2a850ca45ab75a3c83389_417_0.png)

## FIGURE 13-5

As you can see in the screenshot, the `String` data type is associated with five commonly used controls, with the TextBox control set as the default. Whenever a database field that is defined as a `String` data type is added to your form, Visual Studio automatically generates a TextBox control to contain the value.

The other controls marked as associated with the data type (`ComboBox`, `Label`, `LinkLabel`, and `ListBox`) can be optionally used when editing the data source and style.

> NOTE
>
> It's worth reviewing the default controls associated with each data type at this time to make sure you're happy with the types chosen. For instance, all `DateTime` data type variables will automatically be represented with a `DateTimePicker` control, but you may want it to be bound to a MonthCalendar.

Working with data-bound controls is discussed further in Chapter 53, “Datasets and Data Binding” in the online archive.

## ADDING AND POSITIONING CONTROLS

You can add two types of controls to a Windows Form: graphical components that actually reside on the form, and components that do not have a specific visual interface displaying on the form.

You can add graphical controls to your form in one of two ways. The first method is to locate the control you want to add in the Toolbox and double-click its entry. Visual Studio 2017 places it in a default location on the form — the first control will be placed adjacent to the top and left borders of the form, with subsequent controls placed down and to the right.

> NOTE
>
> If the Toolbox is closed when you end your Visual Studio session, it won’t be automatically displayed next time the Windows Forms designer is opened. You can display it again by selecting View > Toolbox from the menu.

The second method is to click and drag the entry in the Toolbox onto the form. As you drag the control over available space on the form, the mouse cursor changes to show you where the control will be positioned. This enables you to directly position the control where you want it, rather than first adding it to the form and then moving it to the desired location. Either way, when the control is on the form, you can move it as many times as you like, so it doesn’t matter how you get the control onto the form’s design surface.

> NOTE
>
> There is actually a third method to add controls to a form: Copy and paste a control or set of controls from another form. If you paste multiple controls at once, the relative positioning and layout of the controls to each other will be preserved. Any property settings will also be preserved; although the control names may be changed because they must be unique on each form.

When you design your form layouts in SnapLines mode (see the previous section), a variety of guidelines display as you move controls around in the form layout. These guidelines are recommended best practice for positioning and sizing markers, so you can easily position controls in context to each other and the edge of the form.

Figure 13-6 shows a Button control being moved toward the top-left corner of the form. As it gets near the recommended position, the control snaps to the exact recommended distance from the top and left borders, and small blue guidelines display.

![](img/4b094f2fedf2a850ca45ab75a3c83389_419_0.png)

## FIGURE 13-6

These guidelines work for both positioning and sizing a control, enabling you to snap to any of the four borders of the form — but they're just the tip of the SnapLines iceberg. When additional components are present on the form, many more guidelines begin to appear as you move a control around.

In Figure 13-7, you can see a second Button control being moved. The guideline on the left is the same as previously discussed, indicating the ideal distance from the left border of the form. However, now additional guidelines display. The blue vertical line on the left side of the control confirms that the control is aligned with the left side of the other Button control already on the form. The other vertical line indicates the ideal gap between two buttons.

![](img/4b094f2fedf2a850ca45ab75a3c83389_419_1.png)

## FIGURE 13-7
