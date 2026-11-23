
## Vertically Aligning Text Controls

One problem with alignment of controls is that the vertical alignment of the text displayed within a TextBox is different compared to a Label. The problem is that the text within each control is at a different vertical distance from the top border of the control. If you simply align these different controls according to their borders, the text contained within these controls would not be aligned.

As shown in Figure 13-8, an additional guideline is available when lining up controls that have text aspects to them. In this example, the Cell Phone label is lined up with the textbox containing the actual Cell Phone value. A line appears and snaps the control in place. You can still align the label to the top or bottom borders of the textbox by shifting it slightly and snapping it to their guidelines, but this guideline takes the often painful guesswork out of lining up text.

![](img/4b094f2fedf2a850ca45ab75a3c83389_420_0.png)

FIGURE 13-8

## Automatic Positioning of Multiple Controls

Visual Studio 2017 gives you additional tools to automatically format the appearance of your controls after they are positioned approximately where you want them. The Format menu, as shown in Figure 13-9, is normally only accessible when you're in the Design view of a form. From here you can have the IDE automatically align, resize, and position groups of controls, as well as set the order of the controls in the event that they overlap each other. These commands are also available via the design toolbar and keyboard shortcuts.

![](img/4b094f2fedf2a850ca45ab75a3c83389_421_0.png)

FIGURE 13-9

The form displayed in Figure 13-9 contains several TextBox controls that originally had differing widths. In most situations, that looks messy and should be cleaned up by setting them all to the same width as the widest control. The Format menu provides you with the capability to automatically resize the controls to the same width, using the Make Same Size . Width command.

> NOTE
>
> The commands in the Make Same Size menu use the first control selected as the template for the dimensions. You can first select the control to use as the template and then add other controls to the selection by holding down the Ctrl key and clicking them.

Alternatively, when all controls are the same size, you can simply ensure they are still selected and resize the group at the same time with the mouse.

You can perform automatic alignment of multiple controls in the same way. First, select the item whose border should be used as a base, and then select all the other elements that should be aligned with it. Next, select Format . Align, and choose which alignment should be performed. In this example, the Label controls have all been positioned with their right edges aligned. This could have been done using the guidelines, but often it's easier to use this mass alignment option.

Two other handy functions are the horizontal and vertical spacing commands. These automatically adjust the spacing between a set of controls according to the particular option you have selected.

## Tab Order and Layering Controls

Many users find it faster to use the keyboard rather than the mouse when working with an application, particularly those that require a large amount of data entry. Therefore it is essential that the cursor moves from one field to the next in the expected manner when the user presses the Tab key.

By default, the tab order is the same as the order in which controls were added to the form. Beginning at zero, each control is given a value in the `TabIndex` property. The lower the `TabIndex`, the earlier the control is in the tab order.

> NOTE
> If you set the `TabStop` property to False, the control will be skipped over when the Tab key is pressed, and there will be no way for a user to set its focus without using the mouse. Some controls can never be given the focus, such as a Label. These controls still have a `TabIndex` property; however, they are skipped when the Tab key is pressed.

Visual Studio provides a handy feature to view and adjust the tab order of every control on a form. If you select View . Tab Order from the menu, the TabIndex values display in the designer for each control, as shown in Figure 13-10. In this example the TabIndex values assigned to the controls are not in order, which would cause the focus to jump all over the form as the Tab key is pressed.

![](img/4b094f2fedf2a850ca45ab75a3c83389_423_0.png)

FIGURE 13-10

You can click each control to establish a new tab order. When you finish, press the Esc key to hide the tab order from the designer. If more than one control on a form has the same TabIndex, the z-order is used to determine which control is next in the tab order. The z-order is the layering of controls on a form along the form’s z-axis (depth) and is generally only relevant if controls must be layered on top of each other. The z-order of a control can be modified using the Bring to Front and Send to Back commands under the Format . Order menu.

## Locking Control Design

When you’re happy with your form design, you will want to start applying changes to the various controls and their properties. However, in the process of selecting controls on the form, you may inadvertently move a control from its desired position, particularly if you’re not using either of the snap layout methods or if you have many controls that are being aligned with each other. Fortunately, Visual Studio 2017 provides a solution in the form of the Lock Controls command, available in the Format menu. When controls are locked, you can select them to change their properties, but you cannot use the mouse to move or resize them, or the form itself.

The location of the controls can still be changed via the Properties grid. Figure 13-11 shows how small padlock icons display on controls that are selected while the Lock Controls feature is active.

![](img/4b094f2fedf2a850ca45ab75a3c83389_424_0.png)

FIGURE 13-11

> NOTE
> You can also lock controls on an individual basis by setting the Locked property of the control to True in the Properties window.

## Setting Control Properties

You set the properties on controls using the Properties window, just as you would for a form's settings. In addition to simple text value properties, Visual Studio 2017 has a number of property editor types, which aid you in setting the values efficiently by restricting them to a particular subset appropriate to the type of property.

Many advanced properties have a set of subordinate properties that can be individually accessed by expanding the entry in the Properties window. Figure 13-12 (left) displays the Properties window for a Label, with the Font property expanded to show the individual properties available.

![](img/4b094f2fedf2a850ca45ab75a3c83389_425_0.png)

FIGURE 13-12

Many properties also provide extended editors, as is the case for Font properties. In Figure 13-12 (right), the extended editor button in the Font property has been selected, causing the Font dialog to appear. Some of these extended editors invoke full-blown wizards, such as the Data Connection property on some data-bound components, whereas others have custom-built inline property editors. An example of this is the Dock property, for which you can choose a visual representation of how you want the property docked to the containing component or form.

## Service-Based Components

Two kinds of components can be added to a Windows Form – those with visual aspects to them and those without. Service-based components such as timers and dialogs, or extender controls such as tooltip and error provider components, can all be used to enhance your application.

Rather than place these components on the form, when you double-click one in the Toolbox, or drag and drop it onto the design surface, Visual Studio 2017 creates a tray area below the Design view of the form and puts the new instance of the component type there, as shown in Figure 13-13.
