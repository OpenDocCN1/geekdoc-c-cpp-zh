```
rtbExample.LoadFile(FileName);
```

# Typical use of RichTextBox control as display control:

+   > Set the **Name** property. Initialize **Text** property to desired string.
+   > If displaying more than one line, set **MultiLine** property to **True**.
+   > Assign **Text** property in code where needed.
+   > If desired, write code to selectively format displayed text.

# Typical use of RichTextBox control as input device:

+   > Set the **Name** property. Initialize **Text** property to desired string.
+   > If it is possible to input multiple lines, set **MultiLine** property to **True**.
+   > In code, give **Focus** to control when needed. Provide key trapping code in **KeyPress** event. Read **Text** property when **LostFocus** event occurs.
+   > If desired, write code to selectively format displayed text.