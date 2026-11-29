Contrast this screenshot with Figure 11-2 that shows the WF 3.5 designer workspace. The old designer is built on the same concepts as Windows Forms, and it uses GDI+ technology.

![](bbox=[0.09, 0.175, 0.755, 0.515])

FIGURE 11-2: The designer supported by WF 3.5

Compared to Figure 11-1, you can see that the old designer used a different layout approach that resembled a flowchart, rather than the new one that is closer to a component diagram. Another eye-catching difference is the grouping of controls in the Toolbox. Although, you can customize the Toolbox content and group controls into tabs by yourself, the WF 4.0 design surface offers you a predefined grouping, in contrast to WF 3.5, where controls were poured into one tab.

# The Hello Workflow Application

To discover a few nice features of WF 4.0, let's build a simple “Hello, World” style application using the Workflow Console Application template so that the application can accept a string parameter to display. Navigate to File ➤ New ➤ Project, and select the Workflow Console subcategory under C#. Take care that .NET Framework 4 is selected as the target framework (as shown in Figure 11-3); otherwise, you create a WF 3.0 or WF 3.5 application. Select the Workflow Console Application, name the project HelloWorkflow, and click OK.