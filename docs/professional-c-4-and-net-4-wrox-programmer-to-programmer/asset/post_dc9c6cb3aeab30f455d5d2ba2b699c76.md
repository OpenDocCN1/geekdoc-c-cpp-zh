
Moving on, you examine the values of some variables and hopefully discover something useful. Then you press F5 to tell the application to continue, so that you can go on to see what happens when the application displays something else after some processing. Unfortunately, the first thing that happens is that the application comes to the foreground, and Windows efficiently detects that your form is visible again and promptly sends it a Paint message. This means, of course, that your break point is hit, but that’s not what you want, unfortunately. More often than not, you want to hit a break point later than when the application is drawing something more interesting, perhaps after you have selected some menu option to read in a file or in some other way changed what is displayed. It looks like you are stuck. Either you do not have a break point in OnPaint() at all, or your application can never get beyond the point where it is displaying its initial startup window.

There is a workaround to this problem.

With a big screen, the easiest way is simply to keep your developer environment window tiled rather than maximized. In addition, you want to keep it well away from your application window, so that your application is never hidden in the first place. Unfortunately, in most cases that is not a practical solution because your developer environment almost certainly has to be visible so that you can get to the breakpoints. An alternative that uses the same principle is to have your application declare itself as the topmost application while you are debugging. You do this by setting a property in the Form class, TopMost, which you can easily do in the InitializeComponent() method:

```
private void InitializeComponent()
{
    this.TopMost = true;
}
```

You can also set this property through the properties window in Visual Studio 2010. Being a TopMost window means your application can never be hidden by other windows (except other topmost windows). It always remains above other windows even when another application has the focus. This is how the Task Manager behaves.

Even with this technique, you have to be careful because you can never be certain when Windows might decide for some reason to raise a Paint event. If you really want to trap some problem that occurs in OnPaint() in some specific circumstance (for example, the application draws something after you select a certain menu option, and something goes wrong at that point), then the best way to do this is to place some dummy code in OnPaint() that tests a condition, which will only be true in the specified circumstances. Then place the break point inside the if block, as shown here:

```
protected override void OnPaint( PaintEventArgs e )
{
    // Condition() evaluates to true when we want to break
    if ( Condition() )
    {
        int i = 0; // <--- SET BREAKPOINT HERE!!!
    }
}
```

This is a quick-and-easy way of setting a conditional break point.

## DRAWING SCROLLABLE WINDOWS

The earlier DrawShapes example worked very well because everything you needed to draw it into the initial window size. This section covers what you need to do if that is not the case.

For this example, you expand the DrawShapes sample to demonstrate scrolling. To make things a bit more realistic, you start by creating an example, BigShapes, in which you make the rectangle and ellipse a bit bigger. Also, while you are at it, you will see how to use the Point, Size, and Rectangle structs by using them to assist in defining the drawing areas. With these changes, the relevant part of the Form1 class looks like this:

```
// member fields
private readonly Point rectangleTopLeft = new Point(0, 0);
private readonly Size rectangleSize = new Size(200, 200);
private readonly Rectangle ellipseRectangle = new Rectangle(100, 100, 200, 200);
private readonly Size ellipseSize = new Size(200, 150);
private readonly Pen bluePen = new Pen(Color.Blue, 3);
private readonly Pen redPen = new Pen(Color.Red, 2);
protected override void OnPaint(PaintEventArgs e)
{
    base.OnPaint(e);
    Graphics dc = e.Graphics;
    if (e.ClipRectangle.Top < 350 || e.ClipRectangle.Left < 250)
    {
        Rectangle rectangleArea =
            new Rectangle(rectangleTopLeft, rectangleSize);
        Rectangle ellipseArea =
            new Rectangle(ellipseTopLeft, ellipseSize);
        dc.DrawRectangle(bluePen, rectangleArea);
        dc.DrawEllipse(redPen, ellipseArea);
    }
}
```

Note that you have also turned the Pen, Size, and Point objects into member fields. This is more efficient than creating a new Pen every time you need to draw anything, as you have been doing so far.

The result of running this example looks like Figure 48-6.

You can see a problem instantly. The shapes do not fit in your 300 x 300 pixel drawing area.

Normally, if a document is too large to display, an application will add scrollbars to let you scroll the window and look at a chosen part of it. This is another area in which if you were building Windows Forms using standard controls, you would simply allow the .NET runtime and the base classes to handle everything for you. If your form has various controls attached to it, then the Form instance will normally know where those controls are located and will automatically know where scrollbars are necessary. The Form instance will automatically adds the scrollbars for you. It is also able to draw correctly the portion of the screen you have scrolled to. In that case, there is nothing you need to do in your code. In this chapter, however, you are taking responsibility for drawing the screen. Therefore, you need to help the Form instance out when it comes to scrolling.

![](img/70ec1e507fa16a933b9a183760a019c9_1551_0.png)

FIGURE 48-6

Adding the scrollbars is actually very easy. The Form can still handle all that for you because the Form does not know how big an area you want to draw in. (The reason it did not do so in the earlier BigShapes example is that Windows does not know they are needed.) You need to determine whether the size of a rectangle that stretches from the top-left corner of the document (or equivalently, the top-left corner of the client area before you have done any scrolling) is big enough to contain the entire document. In this chapter, this area is called the *document area*. As shown in Figure 48-7, the document area for this example is (250 x 350) pixels.

![](img/70ec1e507fa16a933b9a183760a019c9_1551_1.png)

FIGURE 48-7

It is easy to tell the form how big the document is. You use the relevant property, Form.AutoScrollMinSize. Therefore, you can add this code to either the InitializeComponent() method or the Form constructor:

```csharp
private void InitializeComponent() {
    this.components = new System.ComponentModel.Container();
    this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
    this.Text = "Form1";
    this.BackColor = System.Drawing.Color.White;
    this.AutoScrollMinSize = new Size(250, 350);
}
```

Alternatively, the AutoScrollMinSize property can be set using the Visual Studio 2010 properties window. Note that to gain access to the Size class, you need to add the following using statement: using System.Drawing;

Setting the minimum size at application startup and leaving it thereafter is fine in this particular example because you know that how big the screen area will always be. Your document never changes size while this particular application is running. Keep in mind, however, that if your application does things like display contents of files or something else for which the area of the screen might change, you will need to set this property at other times (and in that case you will have to sort out the code manually — The Visual Studio 2010 properties window can help you only with the initial value that a property has when the form is constructed).

Setting AutoScrollMinSize is a start, but it is not yet quite enough. Figure 48-8 shows what the example application looks like now — initially you get the screen that correctly displays the shapes.

![](img/70ec1e507fa16a933b9a183760a019c9_1552_0.png)

FIGURE 48-8

Notice that not only has the form correctly set the scrollbars, but also it is correctly sized them to indicate what proportion of the document is currently displayed. You can try resizing the window while the sample is running — you will find the scrollbars respond properly, and even disappear if you make the window big enough so that they are no longer needed.

However, look at what happens when you actually use one of the scrollbars to scroll down a bit (see Figure 48-9). Clearly, something has gone wrong!

What's wrong is that you haven't taken into account the position of the scrollbars in the code in your OnPaint() override. You can see this very clearly if you force the window to repaint itself completely by minimizing and restoring it (see Figure 48-10).

![](img/70ec1e507fa16a933b9a183760a019c9_1552_1.png)

FIGURE 48-9

![](img/70ec1e507fa16a933b9a183760a019c9_1552_2.png)

FIGURE 48-10
