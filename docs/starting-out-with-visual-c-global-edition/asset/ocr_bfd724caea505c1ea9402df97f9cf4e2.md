# Program B-2 Form1 code in the WebBrowser Demo application

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace WebBrowser_Demo
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
19
20 private void goButton_Click(object sender, EventArgs e)
21 {
22 try
23 {
24 WebBrowser1.Url = new Uri(urlTextBox.Text);
25 }
26 catch (Exception ex)
27 {
28 // Error message for an invalid Web address.
29 MessageBox.Show(ex.Message);
30 }
31 }
32 }
33 }
```

# The ErrorProvider Component

The ErrorProvider component (found in the Components group in the Toolbox) allows you to indicate that the user has entered an invalid value by displaying a blinking error icon (error icon) next to a specific control on the application's form. When the user hovers the mouse pointer over the icon, an error message is displayed as a ToolTip.

When you insert an ErrorProvider component, it appears in the component tray at the bottom of the Designer window with a default name such as ErrorProvider1. In code, when the user enters an invalid value with a specific control, you call the ErrorProvider component's SetError method. Here is the general format for calling the method:

```
ErrorProviderName.SetError(ControlName, ErrorMessage);
```

In the general format, ErrorProviderName is the name of the ErrorProvider component, ControlName is the name of the control that you want to display the error icon next to, and ErrorMessage is the error message to associate with the error. Here is an example:

```
ErrorProvider1.SetError(payRateTextBox, "Invalid pay rate");
```

This statement uses the ErrorProvider1 component to display an error icon next to the payRateTextBox control. When the user hovers the mouse pointer over the error icon, the message Invalid pay rate is displayed as a ToolTip.