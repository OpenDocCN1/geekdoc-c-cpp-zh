![](bbox=[0.236, 0.096, 0.768, 0.403])

FIGURE 12.31 Userform with both frames complete.

a label, Input units, has been added to the top of the frame. To make everything appear well, the frame has been stretched vertically and the option buttons shifted downward. And then the entire userform has been stretched downward a bit.

Without going into as much detail, and following the pattern of the Input units frame, the Output units frame is added to the right. This is shown in Figure 12.31. A convenient way to do this is to copy and paste the Input units frame and then make the necessary adjustments. The names of the four buttons become degCout, degFout, Kout, and degRout, respectively, and the Value property of the degFout button is set to True. This establishes a default conversion from °C to °F. The label is obviously edited to Output units.

Again, referring to our design in Figure 12.24, we install two command buttons in the lower part of the userform and change the names and captions of these to Convert and quit respectively. This is depicted in Figure 12.32.

The controls (objects) on the userform are now complete, as per our design. There are two important tasks left. First, we must add the event handler code that runs when either of the two command buttons is clicked. Second, we need to add a Sub in a module to cause the userform to appear, in essence a startup Sub.

If we double-click the Convert button, a code window opens with the framework statements

```
Private Sub Convert_Click()
End Sub
```