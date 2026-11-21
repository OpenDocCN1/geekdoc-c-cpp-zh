# CHAPTER ELEVEN

```
private void deliverRadioButton_CheckedChanged(object sender, EventArgs e)
{
    const double DELIVERY_CHARGE = 2.00;
    if (deliverRadioButton.Checked)
        price += DELIVERY_CHARGE;
    else
        price -= DELIVERY_CHARGE;
    totalLabel.Text = "Total is " + price.ToString("C");
}
```

Figure 11-14 The deliverRadioButton_CheckedChanged() method

# TWO TRUTHS AND A LIE: USING CHECKBOX AND RADIOBUTTON OBJECTS

+   1. CheckBox objects are GUI widgets that the user can click to select or deselect an option; when a Form contains multiple CheckBoxes, any number of them can be checked or unchecked at the same time.
+   2. RadioButtons are similar to CheckBoxes, except that when they are placed on a Form, only one RadioButton can be selected at a time—selecting any RadioButton automatically deselects the others.
+   3. The default event for a CheckBox is CheckBoxChanged() and the default event for a RadioButton is RadioButtonChanged().

When an application starts, sometimes you want a CheckBox or RadioButton to be selected by default. If so, you can set the CheckBox or RadioButton's Checked property to true.

# ADDING A PictureBox TO A Form

A PictureBox is a Control in which you can display graphics from a bitmap, icon, JPEG, GIF, or other image file type. Just as with a Button or a Label, you can easily drag a PictureBox Control onto a Form in the Visual Studio IDE. Table 11-8 shows the common properties and default event for a PictureBox.

| Property or Method | Description |
| :--- | :--- |
| Image | Sets the image that appears in the `PictureBox` |
| SizeMode | Controls the size and position of the image in the `PictureBox`; values are `Normal`, `StretchImage` (which resizes the image to fit the `PictureBox`), `AutoSize` (which resizes the `PictureBox` to fit the image), and `CenterImage` (which centers the image in the `PictureBox`) |
| Click() | Default event that is generated when the user clicks the `PictureBox` |

Table 11-8 Commonly used PictureBox properties and default event