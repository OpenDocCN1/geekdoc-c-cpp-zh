# Graphics Methods (Revisited)

Before continuing, let's build and look at a little example to demonstrate a couple of (perhaps unexpected) features of graphics methods in Visual C#. Start a new project. Place a single button control (Text property of Draw Line) in the middle of the form. We won't be concerned with proper naming conventions here. We're just playing around. When we click the button, we want to draw a blue line on the form from the upper left corner to the lower right corner. When we click the button again, we want the line to disappear.

This code (the Button1 Click event method) does the trick: private void button1_Click(object sender; EventArgs e)

```
{
    Graphics myGraphics;
    // toggle button text property
    if (button1.Text == "Draw Line")
    {
        button1.Text = "Clear Line";
        lineThere = true;
    }
    else
    {
        button1.Text = "Draw Line";
        lineThere = false;
    }
    myGraphics = this.CreateGraphics();
    if (lineThere)
    {
        myGraphics.DrawLine(Pens.Blue, 0, 0, this.ClientSize.Width - 1, this.ClientSize.Height -
1);
    }
    else
    {
        myGraphics.Clear(this.BackColor);
    }
    myGraphics.Dispose();
}
```

Add this code to the little example.

You need to define and initialize one variable (lineThere) as having form level scope: bool lineThere = false;