39 When you double-click a Label, the automatically generated method name ends with Click(), but when you double-click a LinkLabel, the corresponding method ends with Clicked()

Figure 11-6 shows a Form onto which two LinkLabels have been dragged from the Toolbox in the IDE. The Text properties of the LinkLabels have been changed to “Course Technology Website” and “Read Our Policy”.

![](bbox=[0.21, 0.18, 0.54, 0.31])

# Figure 11-6 A Form with two LinkLabels

If you double-click a LinkLabel in the IDE, a method shell is created for you in the format xxx_LinkClicked(), where xxx is the value of the Name property assigned to the LinkLabel. (This corresponds to what happens when you double-click a Button in the IDE.) For example, Figure 11-7 shows the two generated methods for the Form in Figure 11-6 when the default LinkLabel identifiers linkLabel1 and linkLabel2 are used. In Figure 11-7, all the code was automatically generated except for the two shaded lines. The programmer added those lines to indicate which actions should occur when a user clicks the corresponding LinkLabel in a running application.

```
public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();
    }

    private void linkLabel1_LinkClicked(object sender,
        LinkLabelLinkClickedEventArgs e)
    {
        System.Diagnostics.Process.Start("IExplore",
            "http://www.course.com");
    }

    private void linkLabel2_LinkClicked(object sender,
        LinkLabelLinkClickedEventArgs e)
    {
        System.Diagnostics.Process.Start
            ("@\"C:\\C#\\Chapter.11\\Policy.txt\");
    }
}
```

# Figure 11-7 Two LinkClicked() methods