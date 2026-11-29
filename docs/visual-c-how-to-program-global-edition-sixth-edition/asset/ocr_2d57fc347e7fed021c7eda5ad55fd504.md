```
27 ButtonType = MessageBoxButtons.OK;
28 }
29 // display OK and Cancel Buttons
30 else if (sender == okCancelRadioButton)
31 {
32 ButtonType = MessageBoxButtons.OKCancel;
33 }
34 // display Abort, Retry and Ignore Buttons
35 else if (sender == abortRetryIgnoreRadioButton)
36 {
37 ButtonType = MessageBoxButtons.AbortRetryIgnore;
38 }
39 // display Yes, No and Cancel Buttons
40 else if (sender == yesNoCancelRadioButton)
41 {
42 ButtonType = MessageBoxButtons.YesNoCancel;
43 }
44 // display Yes and No Buttons
45 else if (sender == yesNoRadioButton)
46 {
47 ButtonType = MessageBoxButtons.YesNo;
48 }
49 // only one option left--display Retry and Cancel Buttons
50 else
51 {
52 ButtonType = MessageBoxButtons.RetryCancel;
53 }
54 }
55
56 // change Icon based on option chosen by sender
57 private void iconType_CheckedChanged(object sender, EventArgs e)
58 {
59 if (sender == asteriskRadioButton) // display asterisk Icon
60 {
61 IconType = MessageBoxIcon.Asterisk;
62 }
63 // display error Icon
64 else if (sender == errorRadioButton)
65 {
66 IconType = MessageBoxIcon.Error;
67 }
68 // display exclamation point Icon
69 else if (sender == exclamationRadioButton)
70 {
71 IconType = MessageBoxIcon.Exclamation;
72 }
73 // display hand Icon
74 else if (sender == handRadioButton)
75 {
76 IconType = MessageBoxIcon.Hand;
77 }
```