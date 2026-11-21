![](bbox=[0.35, 0.12, 0.85, 0.42])

# **FIGURE 11.19** A line object with a text box

where x and y are the coordinates on the graph of the lower left corner of the text box in which the text string appears.

To see the options for the special characters, under the Contents tab in Help, click on Handle Graphics Property Browser, then click on Core Objects, and then choose Text. The special characters are shown in a table under the String property. The special characters include letters of the Greek alphabet, arrows, and characters frequently used in equations. For example, Figure 11.19 displays the Greek symbol for pi and a right arrow within the text box.

```
```
>> x = -4:0.2:4;
>> y = sin(x);
>> hp = line(x,y,'LineWidth',3);
>> thand = text(2,0,'Sin(\pi) \rightarrow')
```
```

Using get will display properties of the text box, such as the following:

```
```
>> get(thand)
  BackgroundColor = none
  Color = [0 0 0]
  EdgeColor = none
  EraseMode = normal
  Editing = off
  Extent = [1.95862 -0.0670554 0.901149 0.110787]
  FontAngle = normal
  FontName = Helvetica
```
```