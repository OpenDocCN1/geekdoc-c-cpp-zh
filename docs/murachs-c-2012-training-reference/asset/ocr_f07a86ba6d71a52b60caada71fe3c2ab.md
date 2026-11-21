# # How to work with controls

Although you'll use label, text box, and button controls on almost every form you develop, their functionality is limited. As a result, you need to know how to use some of the other controls provided by the .NET Framework. In particular, you need to learn how to use the five controls presented in the topics that follow.

# ## Five more types of controls

Figure 10-1 shows a form that contains two combo boxes, one list box, one group box, two radio buttons, and a check box. Although you've undoubtedly used these controls when working with Windows programs, take a moment to consider these controls from a programmer's point of view.

You can use a combo box to let the user select one item from a list of items. That reduces the amount of typing that's required by the user, and it reduces the chance that the user will enter invalid or inaccurate data. As you'll see in the next figure, you can also create combo boxes that let the user enter text that doesn't appear in the list.

Like a combo box, a list box lets the user select an item from a list of items. However, the list portion of a list box is always visible. In contrast, the list portion of a combo box is typically hidden until the user clicks the arrow at the right side of the control. The user can also select two or more items from a list box, but can only select a single item from a combo box.

Radio buttons provide a way to let the user select one item from a group of items. To create a group of radio buttons, you can place two or more radio buttons within a group box. Then, when the user selects one radio button, all the other radio buttons in the group are automatically deselected. Since the user can only select one radio button within each group, these buttons present mutually exclusive choices.

Check boxes provide a way to present the user with choices that are not mutually exclusive. That means that if the user checks or unchecks one check box, it doesn't affect the other check boxes on the form.