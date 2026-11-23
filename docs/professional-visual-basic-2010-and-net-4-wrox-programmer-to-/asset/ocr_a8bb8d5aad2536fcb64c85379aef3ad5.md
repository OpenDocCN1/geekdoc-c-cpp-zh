![](bbox=[0.146, 0.083, 0.752, 0.376])

# FIGURE 25-13

Figure 25-13 shows two alternatives for the Ribbon control, for backward compatibility. Previously, if you were customizing a ribbon bar for Office 2007 under Visual Studio 2005 and VSTO 2005 SE, then you didn't have access to a visual designer for the ribbon bar. Instead, you needed to create and edit an XML file, which would defined your ribbon and the controls that were placed on it. There was neither a designer nor a tool customized for this task.

With the release of Visual Studio 2008, the VSTO team had an opportunity to create a visual designer for the ribbon bar. Thus, unless you are working with a legacy XML definition file, you should always select the ribbon with visual design support. Once you have modified the name of the new control to DocRibbon, select OK and return to Visual Studio. The control template will generate the control and open in Design view.

In Design mode, note that if you open the control Toolbox, you have a new category of controls available at the top. The Office Ribbon Controls, shown on the left in Figure 25-14, provide a list of controls that you can add to the default ribbon. Note that these controls are Windows Forms controls, not WPF controls.

![](bbox=[0.146, 0.642, 0.752, 0.915])

# FIGURE 25-14