
```cpp
void CTableWizardDlg::OnRemoveAll()
{
    // TODO: Add your control notification handler code here
    m_SelectedFields.ResetContent();

    // Since the Selected Fields list is now empty,
    // disable the Remove buttons
    m_RemoveOne.EnableWindow(FALSE);
    m_RemoveAll.EnableWindow(FALSE);
}
```

- 39. Test your program

![](img/8d750926e7c1e0d6ded8725292a4384d_649_0.png)

- 40. Return to MSVC.

## 20.2 Combo Boxes

### 20.2.1 Overview

A combo box is a Windows control that holds a list of items. Each item can be a null-terminated string or it can be made of a bitmap and a string. A combo box shares a lot of characteristics with a list but there are more variances of a combo box.

As far as looks are concerned, there are two types of combo boxes. The most regularly used combo box is made of two sections. The main part is an edit box. On the right of the edit box, there is a button with a down pointing arrow:

![](img/8d750926e7c1e0d6ded8725292a4384d_649_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_650_0.png)

To use this type of combo box, the user would click the down pointing arrow button. This causes a list of items to display. If the user finds the desired item in the list, he or she can click it. The item clicked becomes the selection and it gets in the edit box side of the combo box:

![](img/8d750926e7c1e0d6ded8725292a4384d_650_1.png)

If the user does not find the desired item, he or she can click the down pointing arrow. In this case, no selection is made and the combo box remains as it was before the button was clicked, whether it had an item or not.

![](img/8d750926e7c1e0d6ded8725292a4384d_650_2.png)

A combo box is called “Drop Down” or Drop List if it is made of an edit box and a down pointing arrow, as described above. Another type of combo box is referred to as Simple. This kind displays its items like a list box. The user does not have to click an arrow button to display the list. When a simple combo box displays, the user can locate the desired item in the list and click it. The selected item becomes the value of the edit side.

Like a list box or a group of radio buttons, a combo box is used to display a list of items to the user to select from. Like a series of radio buttons, a combo box allows the user to select only one item from the list. Like the list box control, if the number of items is higher than the allocated space can accommodate, the combo box is equipped with a vertical scroll bar, whether it is a drop type or a simple kind:

![](img/8d750926e7c1e0d6ded8725292a4384d_650_3.png)

Over a list box, a combo box (especially the drop kinds) has the advantage of saving space as it can use only as much space as a combination of an edit box and a small button.

### Practical Learning: Introduction to Combo Boxes

- 1. Start a new MFC Application and name it Clarksville Ice Cream
- 2. Create it as a Dialog Based without the About Box. Set the Dialog Title to Clarksville Ice Cream
- 3. Click Finish

### 20.2.2 Combo Box Properties

To create a combo box, you can click the Combo Box button on the Controls toolbar and click its parent window. After adding a combo box, if you want to immediately create its strings, in the Properties window, click the Data field. To create the list of items, type the items separated by a semi-colon

By default, a newly added combo box is of drop down type. The kind of display is controlled by the Type combo box of the Properties window and its default value is Drop down. This is programmatically equivalent to adding the CBS_DROPDOWN style. A drop down combo box allows the user to type a new value if the desired string is not in the list. To do this, the user can click the edit side of the control and start typing. If the user types a string that is longer than the width of the edit box part, the control would cause the computer to start making a beep sound, indicating that the user cannot type beyond the allocated length. If you want the user to be able to type a long string, check or set to True the Auto HScroll property. If you are programmatically creating the control, you can do this by adding the CBS_AUTOHSCROLL style.

If you do not want the user to be able to type a new string, set the Type property to Drop List or create the control with a CBS_DROPDOWNLIST style. With this type, whether the user clicks the edit part or the arrow button, the list would drop. If the user finds the desired value and clicks it, the list retracts and the new selection displays in the edit part of the control. If the user does not find the desired item in the list, he or she can click the edit box or the arrow button. In this case, the selection would not be changed. If you want the list part of the combo box to always display, like the list box control, set the Type property to Simple or create it with the CBS_SIMPLE style.

As described above, when the list of items is too long for the reserved rectangular area of the list side to display, the control gets automatically equipped with a vertical scroll bar. This is because its Vertical Scroll check box or property is automatically checked or set to True. If you allow or add this style, if the list is not too long and can be accommodated to the rectangle, no scroll bar would be displayed. If the list is too long and you set this property, then a vertical scroll bar would automatically appear on the control. If you insist on displaying a vertical scroll bar even if the rectangle is long enough to display all items, check the Disable No Scroll check box or set it to True. In this case, if the rectangle can accommodate all items, a disabled vertical scroll bar would appear on the control, by either checking the Disable No Scroll check box or setting it to True, or creating the combo box with the WS_HSCROLL window style. Based on this convenience, unless you have a strong reason to do otherwise, you should always allow the vertical scroll bar.

The combo boxes we have mentioned so far are created by their control, in which case the combo boxes are responsible for creating and updating their list. You can create a combo box that relies on its owner for all related operations. Such a combo box is referred to as owner draw. When an owner is responsible for drawing the items of a combo box, it can set the value of each item as it sees fit. For example, different items of the same list can use different fonts. They can display different types of items and they can even draw anything on their line. The ability to feature a combo box as owner draw or not is specified using the Owner Draw combo box of the Properties window. Its default value is No. To create an owner draw combo box where all items have the same height, set this property to the Fixed value. This is equivalent to adding the CBS_OWNERDRAWFIXED style to a dynamic combo box. On the other hand, if you want items to have different heights, set the Owner Draw value to Variable or create the control with a CBS_OWNERDRAWVARIABLE style.

### Practical Learning: Adding Combo Boxes

- 1. From the Controls toolbox, click the Group Box button and draw a large rectangle on the left side of the dialog box

- 2. On the Controls toolbox, click the Combo Box button and click inside the previously added group box

- 3. Design the dialog box as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_652_0.png)

| Control | ID | Caption | Other Properties |
| :--- | :--- | :--- | :--- |
| Group Box | | Products | |
| Static Text | | Container: | |
| Combo Box | IDC_CONTAINER | Container: | Type: Drop List<br>Data: Cone;Cup; Bowl<br>Sort: False |
| Static Text | | Topping: | |
| Combo Box | IDC_TOPPING | Topping: | Data: None;Cookies;Peanuts;M&M<br>Sort: False |
| Static Text | | Scoops: | |
| Combo Box | IDC_SCOOPS | Scoops: | Data: One;Two;Three<br>Sort: False |
| Group Box | | Flavor | |
| Combo Box | IDC_FLAVORS | | Type: Simple |
| Group Box | | Order Summary | |
| Static Text | | Tax Rate: | |
| Edit Box | IDC_TAX_RATE | | Align Text: Right |
| Static Text | | Sub Total: | |
| Edit Box | IDC_SUB_TOTAL | | Align Text: Right |
| Static Text | | Tax Amount: | |
| Edit Box | IDC_TAX_AMOUNT | | Align Text: Right |
| Static Text | | Order Total: | |
| Edit Box | IDC_ORDER_TOTAL | | Align Text: Right |
| Button | IDC_CALCULATE_BTN | C&alculate | |
