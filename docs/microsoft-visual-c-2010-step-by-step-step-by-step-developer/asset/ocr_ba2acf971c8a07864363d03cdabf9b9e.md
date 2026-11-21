![](bbox=[0.23, 0.08, 0.55, 0.32])

+   3. Verify that the drop-down list in the bottom right corner of the list box is set to Static, and then double-click bellRingersFontStyle.

+   4. In the XAML pane, verify that the bellRingersFontStyle style has been applied to the label1 control, as shown in bold type here:

```
<Label Content="First Name" ... Style="{StaticResource bellRingersFontStyle}"/>
```

+   5. Apply the same style to the following controls. You can either use the property resource editor or add the style manually to each control by editing the XAML definitions:

+   - label2
+   - label3
+   - isCaptain
+   - towerNames
+   - label4
+   - yearsExperience
+   - methods

> > Note Applying the style to the yearsExperience group box and the methods list box automatically causes the style to be used by the items displayed in these controls.

+   6. Apply the bellRingersStyle style to the following controls:

+   - firstName
+   - lastName
+   - add
+   - clear