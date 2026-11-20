# Example 9-2

# Blackboard (Revisited)

+   1. Here, we will modify the Blackboard example so the graphics are persistent. That way, you'll never lose your masterpiece! The modifications are simple. Load Example 9-1.

+   2. We need to change how the panel graphics object is constructed. This is done in the frmBlackboard Load event (the new and/or modified code is shaded): private void frmBlackboard_Load(object sender, EventArgs e) {

```
// establish color choices
lblGray.BackColor = Color.Gray;
lblBlue.BackColor = Color.Blue;
lblGreen.BackColor = Color.LightGreen;
lblCyan.BackColor = Color.Cyan;
lblRed.BackColor = Color.Red;
lblMagenta.BackColor = Color.Magenta;
lblYellow.BackColor = Color.Yellow;
lblWhite.BackColor = Color.White;
// set up graphics object and drawing pen
leftColor = Color.Gray;
lblLeftColor.BackColor = leftColor;
rightColor = Color.White;
lblRightColor.BackColor = rightColor;
// create objects
pnlDraw.BackgroundImage = new Bitmap(pnlDraw.ClientSize.Width,
pnlDraw.ClientSize.Height, System.Drawing.Imaging.PixelFormat.Format24bppRgb);
blackboard =
Graphics.FromImage(pnlDraw.BackgroundImage);
myPen = new Pen(leftColor);
}
```

+   3. A new bitmap and graphics object must be generated when starting a new drawing in the mnuFileNew Click event (added code is shaded): private void mnuFileNew_Click(object sender, EventArgs e) {

```
// Make sure user wants to start over
if (MessageBox.Show("Are you sure you want to start a new drawing?", "New Drawing",
MessageBoxButtons.YesNo, MessageBoxIcon.Question) == DialogResult.Yes) {
pnlDraw.BackgroundImage = new Bitmap(pnlDraw.ClientSize.Width,
pnlDraw.ClientSize.Height, System.Drawing.Imaging.PixelFormat.Format24bppRgb);
blackboard =
```