![](bbox=[0.306, 0.071, 0.683, 0.293])

FIGURE 20.16 Multiple toolbars stacked within the same panel.

# Note

The sharing of space (vertically or horizontally) within a ToolStripContainer is sometimes referred to as rafting. The ToolStrip controls are free to float anywhere within the panel.

A few other intricacies are involved with form/control layout and positioning, but we have now covered the basics. With these concepts in hand and a general design for your form, you can start using the Windows Forms Designer.

# Control Appearance and Behavior

A control's appearance is set via the same set of basic properties used to control form appearance: Items such as ForeColor, BackColor, and Font make an appearance on most controls.

# Visual Styles

One item of interest is the capability for a control to automatically alter its appearance to conform to the currently selected “Desktop Theme” if it’s running on Windows XP, Windows Vista, Windows 7, or Windows 8. This capability is enabled by a call to the Application.EnableVisualStyles method. This line of code is automatically included for you by default as the first line in the Main method. This location is ideal because it must be called before the controls in the application are actually created. If you remove the call, you can easily compare the appearance with and without the effects enabled. Figure 20.17 shows a form without visual styles enabled (left) alongside one with visual styles enabled (right).