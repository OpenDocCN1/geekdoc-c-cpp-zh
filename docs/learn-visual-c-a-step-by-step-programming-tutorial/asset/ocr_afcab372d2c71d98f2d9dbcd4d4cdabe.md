![](bbox=[0.02, 0.02, 0.65, 0.36])

Other controls in tray:

![](bbox=[0.42, 0.42, 0.58, 0.45])

+   4. Form level scope declarations code: Graphics blackboard;

```
Pen myPen;
bool drawingOn;
int xPrevious, yPrevious;
Color leftColor, rightColor;
```

These are used to do drawing. drawingOn indicates if drawing process is active.

+   5. Use this code in each indicated method.

Use this code in the frmBlackboard Load method to set up selection and drawing colors and form drawing objects: private void frmBlackboard_Load(object sender, EventArgs e) {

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
```