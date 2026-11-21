Tip. If the Toolbox is not displayed, select Toolbox on the View menu, and it should appear in the toolbar to the left. Select Common XAML Controls to display the contents of the Toolbox. Also, note that you can type the code for a control directly into the XAML window for a page; you don't have to drag controls from the Toolbox.

This TextBlock will provide the title for the page.

+   6. Set the properties of the TextBlock control by using the values in the following table:

| Property | Value |
| :--- | :--- |
| HorizontalAlignment | Left |
| Margin | 400,90,0,0 |
| TextWrapping | Wrap |
| Text | Adventure Works Customers |
| VerticalAlignment | Top |
| FontSize | 50 |

You can set these properties by using the Properties window or by typing the equivalent XAML markup into the XAML window, as shown here in bold:

```
<TextBlock HorizontalAlignment="Left" Margin="400,90,0,0" TextWrapping="Wrap" Text="Adventure Works Customers" VerticalAlignment="Top" FontSize="50"/>
```

The resulting text should appear in the Design View window.

![](bbox=[0.182, 0.542, 0.885, 0.912])