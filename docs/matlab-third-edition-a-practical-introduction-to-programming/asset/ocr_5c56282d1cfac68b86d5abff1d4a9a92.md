```
>> figure('Color',[1 1 1])
>> pts = 0:0.12*pi;
>> xcir = cos(pts);
>> ycir = sin(pts);
>> line(xcir,ycir, 'LineStyle','-', ...
   'LineWidth',4,'Color','r')
>> axis square
>> axis off
```

The text graphics function allows text to be printed in a Figure Window, including special characters that are printed using \specchar, where "specchar" is the actual name of the special character. The format of a call to the text function is

```
text(x,y,'text string')
```

where x and y are the coordinates on the graph of the lower left corner of the text box in which the text string appears. The special characters include letters of the Greek alphabet, arrows, and characters frequently used in equations. For example, Figure 11.21 displays the Greek symbol for pi and a right arrow within the text box.

```
>> x = -4:0.2:4;
>> y = sin(x);
>> hp = line(x,y,'LineWidth',3);
>> thand = text(2,0,'Sin(\pi)\rightarrow')
```

Using get will display properties of the text box, such as the following:

```
>> get(thand)
  BackgroundColor = none
  Color = [0 0 0]
  EdgeColor = none
  Editing = off
  Extent = [1.95862 -0.0670554 0.901149 0.110787]
  FontAngle = normal
  FontName = Helvetica
  FontSize = [10]
  FontUnits = points
  FontWeight = normal
  HorizontalAlignment = left
  LineStyle = -
  LineWidth = [0.5]
  Margin = [2]
  Position = [2 0 0]
  Rotation = [0]
  String = 'Sin(\pi)\rightarrow'
  Units = data
  Interpreter = tex
  VerticalAlignment = middle
  etc.
```