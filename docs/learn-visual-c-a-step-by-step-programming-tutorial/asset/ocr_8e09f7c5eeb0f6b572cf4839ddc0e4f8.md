```
}
7. Use this code in the pnlDraw Paint event. This code draws/fills the rectangle or ellipse if it is in the panel control: private void pnlDraw_Paint(object sender, PaintEventArgs e) {
    Graphics myGraphics;
    Pen myPen;
    Brush myBrush;
    myGraphics = pnlDraw.CreateGraphics();
    myGraphics.Clear(pnlDraw.BackColor);
    // fill before draw to keep border
    if (isFilled)
    {
        // paint with brush of random color
        myBrush = new SolidBrush(Color.FromArgb(fillRed, fillGreen, fillBlue)); if
(rdoRectangle.Checked)
        {
            myGraphics.FillRectangle(myBrush, myRectangle);
        }
        else
        {
            myGraphics.FillEllipse(myBrush, myRectangle);
        }
        myBrush.Dispose();
    }
    if (isDrawn)
    {
        // draw with pen 3 pixels wide
        myPen = new Pen(Color.Black, 3);
        if (rdoRectangle.Checked)
        {
            myGraphics.DrawRectangle(myPen, myRectangle);
        }
        else
        {
            myGraphics.DrawEllipse(myPen, myRectangle);
        }
        myPen.Dispose();
    }
    myGraphics.Dispose();
}
```