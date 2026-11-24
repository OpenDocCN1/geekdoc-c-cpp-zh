the option image can be given to specify an image to place to the left of the text value. Finally, we mention the tag option for insert that can be used to specify a tag for the inserted row. This allowed the use of the subcommand `ttktreewiew` tag configure to configure the background color. In addition, we can adjust foreground color, font, or image for an item.

# Column properties

The columns can be configured on a per-column basis. Columns can be referred to by the name specified through the columns argument or by number starting at 1 with "#0" referring to the tree column. The column headings can be set through the `ttktreewiew` heading subcommand. The headings, similar to the button widget, can be text, an image, or both. The text placement of the heading may be positioned through the anchor option. For example, this command will center the text heading of the first column:

```
tcl(treewiew, "heading", 1, text = "Host", anchor = "center")
```

The `ttktreewiew` column subcommand can be used to adjust a column's properties, including the size of the column. The option width is used to specify the pixel width of the column (the default is large); as the widget may be resized, we can specify the minimum column width through option minwidth. When more space is allocated to the tree widget than is requested by the columns, columns with a TRUE value specified to the option stretch are resized to fill the available space. Within each column, the placement of each entry within a cell is controlled by the anchor option, using the compass points.

For example, this command will adjust properties of the lone column of treewiew:

```
tcl(treewiew, "column", 1, width = 400, stretch = TRUE, anchor = "w")
```

# Example 20.3: A convenience function for populating a table

We put the above commands together into a convenience function for subsequent use. The following assumes `m` is a character matrix. It returns a list containing the enclosing frame and the treview object.

```
populate_rectangular_treewiew <- function(parent, m) {
  enc_frame <- ttkframe(parent)
  frame <- ttkframe(enc_frame)
  tpack(frame, expand = TRUE, fill = "both")
  treview <- ttkttreewiew,
  columns = seq_len(ncol(m)),
  show = "headings")
  addScrollbars(frame, treview)
  ttkpack.propagate(enc_frame, FALSE) # size from frame
}
```