![](bbox=[0.4, 0.01, 0.78, 0.2])

When done, the form should look like this:

+   4. Form level scope declarations: bool isHot;

+   5. Use this code in the hsbTemp Scroll event.

```
private void hsbTemp_Scroll(object sender, ScrollEventArgs e) {
    double tempF, tempC;
    // Read F and convert to C - divide by 10 needed since Value is tenths of degrees tempF =
    Convert.ToDouble(hsbTemp.Value) / 10; // check to see if changed from hot to cold or vice versa
    if (isHot && tempF < 70) {
        // changed to cold
        isHot = false;
        lblBlue.BringToFront();
        hsbTemp.BringToFront();
    }
    else if (!isHot && tempF >= 70) {
        // changed to hot
        isHot = true;
        lblRed.BringToFront();
        hsbTemp.BringToFront();
    }
    txtTempF.Text = String.Format("{0:f1}", tempF); tempC = (tempF - 32) * 5 / 9;
    txtTempC.Text = String.Format("{0:f1}", tempC); }

```

This code determines the scroll bar Value as it changes, takes that value as Fahrenheit temperature, computes Celsius temperature, and displays both values. A blue label is used for cold temperatures, a red label for warm temperatures.

+   6. Give the program a try. Make sure it provides correct information at obvious points. For example, 32.0 F better always be the same as 0.0 C! What happens around 70 F? Here's a run I made: