You can customize the WorkflowDesigner before adding it to the application. In this case, a default Sequence activity is added.

Finally, the designer and property window are inserted into the main window. The final result (see Figure 26-22) allows the end user to create or edit workflows. Saving the workflow is left as an exercise for you (but the WorkflowDesigner.Save and WorkflowDesigner.Load methods would likely come in handy).

![](bbox=[0.14, 0.2, 0.71, 0.52])

FIGURE 26-22

# SUMMARY

While Windows Workflow Foundation does not have the visual glitz of WPF or the broad reach of WCF, it is a highly useful addition to the .NET Framework. Most business applications have some need for workflows, and having a standard means of creating a workflow ensures that the workflow is fully featured and accurately reflects business needs. As WF is readily available with the .NET Framework, you no longer need to create your own workflow capabilities for each application. Moreover, WF is extensible, so you can take advantage of it in your applications without being limited to the included features.

As with the other components of the .NET Framework, WF integrates well into other applications, including Windows Forms and ASP.NET applications. It provides the means to extract the frequently complex workflow from those applications and to graphically design it. This graphical representation can be used to communicate the process to business users, increasing the chance that the workflow is represented correctly. Finally, as business needs change, it is a simple process to update the workflow, without requiring changes to the core application.