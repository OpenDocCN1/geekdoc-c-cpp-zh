Font: Bold, Size 10
Text: Celsius

**textBox2:**
Name: txtTempC
BackColor: White
Font: Bold, Size 10
ReadOnly: True
Text: 0.0
TextAlign: Center

**Label3:**
Name: lblBlue
AutoSize: False
BackColor: Blue
Text: [blank]

**label4:**
Name: lblRed
AutoSize: False
BackColor: Red
Text: [blank]

**hScrollBar1:**
Name: hsbTemp
LargeChange: 10
Maximum: 1209
Minimum: -600
SmallChange: 1
Value: 320

Note the scroll bar properties (Value, Minimum, Maximum, SmallChange, LargeChange) are in tenths of degrees. The initial temperatures are initialized at 32.0 F (Value = 320 tenths of degrees) and 0.0 C, known values. We want an “achievable maximum” of 120.0 degrees or a value of 1200. Why, then, is Maximum = 1209 and not 1200? Recall the formula for the actual Maximum to use is: Maximum = Achievable Maximum + LargeChange – 1

Or, using our numbers:

Maximum = 1200 + 10 – 1 = 1209