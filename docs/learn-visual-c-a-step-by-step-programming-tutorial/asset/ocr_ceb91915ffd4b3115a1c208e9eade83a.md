# Example 10-8

# Help System Display

+   1. Start a new application. In this simple project, we will show how to display our example help system using <F1> and programmatic control. Add a button control and help provider control to the form. Set these properties:

Form1:
Name frmHelp
Text Help Example
HelpNavigator TableOfContents

button1:
Name btnHelp
Text &Help

helpProvider1:
Name hlpExample

My form now looks like this:

![](bbox=[0.36, 0.5, 0.67, 0.62])

Other controls in tray:

![](bbox=[0.44, 0.68, 0.59, 0.71])

+   2. Copy the example help file (Sample.chm in LearnVCS\VCS Code\Class 10\Sample Help folder into the Bin\Debug folder of this application (you may have to create the folder first). We will use the Application.StartupPath parameter to load the file.

+   3. Use this code in the frmHelp Load event to establish help file path: private void frmHelp_Load(object sender; EventArgs e) {

```
hlpExample.HelpNamespace = Application.StartupPath + "\\sample.chm"; }
```

+   4. Use this code in the btnHelp Click event to programmatically display the help file: private void btnHelp_Click(object sender; EventArgs e) {

```
Help.ShowHelp(this, hlpExample.HelpNamespace);
```