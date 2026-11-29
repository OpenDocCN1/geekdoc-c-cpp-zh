Figure 6-4 shows the four different cell style options using the preceding code as well as an example of each style from the built-in applications.

![](bbox=[0.08, 0.14, 0.63, 0.55])

# FIGURE 6-4

The visual styles such as the text font size and color of the built-in views can also be changed in GetCell like this:

```
cell.DetailTextLabel.Font = UIFont.SystemFontOfSize(20); //bigger
cell.DetailTextLabel.TextColor = new UIColor(0, 0, 255, 255); //blue
```

# Presenting Grouped Data

Short lists such as the seven colors used in previous examples are easy to navigate and unlikely to cause performance problems. However, when you need to display dozens, hundreds, or thousands of rows (for example, the Songs list in the iPod application), a little more code is required to ensure your application is responsive and follows the iPhone Human Interface Guidelines. To address these concerns you need to:

+   - Implement reusable cell objects in your table
+   - Use grouping and possibly an index to make your table easier to navigate

The GetCell method is called whenever a new row is scrolled into view, so the code shown in Listing 6-1 would return a new UITableViewCell object for every row that comes into view. A table with the default layout and cell size shows only about 10 rows on an iPhone-sized screen, but without