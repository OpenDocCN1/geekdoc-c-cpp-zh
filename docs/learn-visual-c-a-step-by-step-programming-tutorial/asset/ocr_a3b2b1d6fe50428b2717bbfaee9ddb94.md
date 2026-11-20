+   Text [Blank]
+   TextAlign Center
+   
+   textBox3:
+   Name txtArea
+   BackColor Light Yellow
+   ReadOnly True
+   Text [Blank]
+   TextAlign Center
+   
+   button1:
+   Name btnCompute
+   Text &Compute

The finished form appears as:

![](bbox=[0.32, 0.36, 0.67, 0.59])

+   4. Add a general method (CircleGeometry) that computes the circumference and area of a circle: public double[] CircleGeometry(double diameter) {

```
double [] geometry = new double[2];
geometry[0] = Math.PI * diameter; // circumference
geometry[1] = Math.PI * diameter * diameter / 4; // area
return(geometry);
}
```

Notice the variable diameter is input and an array (geometry) contains the outputs. geometry[0] holds the circumference and geometry[1] holds the area.

+   5. Use this code in the txtDiameter KeyPress event for key trapping: private void txtDiameter_KeyPress(object sender, KeyPressEventArgs e) {

```
// only allow numbers, a single decimal point, negative sign, backspace or enter if ((e.KeyChar
> '0' && e.KeyChar < '9') || (int) e.KeyChar == 8) {
// number or backspace
e.Handled = false;
```