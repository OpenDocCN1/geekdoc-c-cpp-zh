7. Click the **Windows Media Player** on the Form, and then click the **Property Pages** button in its property list. Browse for the **beethoven5.mid** file on your Student Disk. Select it, click **Open**, and then click **OK**.

8. Drag a `Label` to the lower-left portion of the `Form`. Change its `Text` property to the following:

+   - Learn an instrument.
+   - Learn composition.
+   - World-renowned faculty.
+   - Reasonable prices.
+   - Call 1-800-555-1776.

Change the `Font` of the `Label` to Century 12. Set its `Visible` property to `false`.

9. Double-click the button to expose the `button1_Click()` method and the rest of the code that goes with the `Form`. In the `Form1` class, before the constructor, add the following declarations. Change the reference to the `beethoven.png` file if you have stored it in a different location:

```
```
private Image image =
    Image.FromFile("C:\\Chapter.16\\beethoven.png");
private Graphics g;
```
```

10. Within the constructor, after the `InitializeComponent()` statement, add the following to get the graphics context for the `Form`

```
```
g = this.CreateGraphics();
```
```

11. Add the following statements within the `button1_Click()` method to display the previously invisible components and to add the image of Beethoven to the `Form`:

```
```
label1.Visible = true;
label2.Visible = true;
axWindowsMediaPlayer1.Visible = true;
g.DrawImage(image, 300, 220, 150, 150);
```
```

12. Save the project, and then execute it. When the `Form` appears, it contains only a button. Click the button to display the two labels, the media player, and the image. Figure 16-35 shows the program during execution.