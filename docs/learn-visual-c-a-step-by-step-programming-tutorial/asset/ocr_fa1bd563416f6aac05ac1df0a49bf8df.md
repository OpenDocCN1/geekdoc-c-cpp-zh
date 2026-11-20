```
myBrush = new System.Drawing.SolidBrush(slice[i].Slice Color);
pieChart.FillPie(myBrush, myRectangle, startAngle, slice[i].SweepAngle);
pieChart.DrawPie(System.Drawing.Pens.Black, myRectangle, startAngle, slice[i].SweepAngle);
startAngle += slice[i].SweepAngle;
myBrush.Dispose();
}
pieChart.DrawEllipse(System.Drawing.Pens.Black, myRectangle); pieChart.Dispose();
}
}
```

```
class PieSlice
{
  public float SweepAngle;
  public System.Drawing.Color SliceColor;
  public PieSlice(float a, System.Drawing.Color c)
  {
    this.SweepAngle = a;
    this.SliceColor = c;
  }
}
```

Each of the drawing object/methods is prefaced with System.Drawing. This can be avoided by placing this line: using System.Drawing;

at the top of the class definition file with the other using statements.

To use the PieChart class in your application, first add the class to your project. Then determine the number of slices (n), the array of values (y) and an array of colors (c). Of course, you can name these variables anything you'd like. The pie chart is then constructed using: Pie Chart myPieChart;
myPieChart = new PieChart(n, y, c);

To draw this chart on a panel control (myPanel), use the Draw method: myPieChart.Draw(myPanel);