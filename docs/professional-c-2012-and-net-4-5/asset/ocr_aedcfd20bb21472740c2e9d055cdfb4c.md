methods typically used that enable you to do this. In addition, a workflow may need to save and restore its state, for example, when a long wait is needed.

A workflow is constructed from a number of activities, and these activities are executed at runtime. An activity might send an e-mail, update a row in a database, or execute a transaction on a back-end system. A number of built-in activities can be used for general-purpose work, and you can also create your own custom activities and plug these into the workflow as necessary.

With Visual Studio 2012, there are now effectively two versions of Workflow with different types—the 3.x version, which shipped with the .NET Framework 3 (namespace System.Workflow and its subspaces, which is also used by SharePoint 2010), and the 4.x version (namespace System.Activities and its subspaces), which ships since the .NET Framework 4. This chapter concentrates on the latest version of Workflow, and we’ll begin with the canonical example that everyone uses when faced with a new technology—Hello World.

# HELLO WORLD

Visual Studio 2012 contains built-in support to create workflow projects for both the 3.x and 4.x versions of the frameworks. When you open the New Project dialog, you see a list of workflow project types, as shown in Figure 45-1.

![](bbox=[0.08, 0.405, 0.74, 0.675])

FIGURE 45-1

Ensure that you select .NET Framework 4 or 4.5 from the version combo box, and then choose Workflow Console Application from the available templates. This constructs a simple console application that includes a workflow template and also a main program, which executes this template.

Next, drag a WriteLine activity from the toolbox onto the design surface so that you have a workflow that looks like the one shown in Figure 45-2. The WriteLine activity is within the Primitives category of the toolbox.

![](bbox=[0.7, 0.755, 0.9, 0.805])

FIGURE 45-2

The WriteLine activity includes a Text property that you can set either on the design surface by simply entering inline text, or by displaying the property grid. Later in the section, “Custom Activities,” you see how to define your custom activities to use this same behavior.

The Text property is not just a simple string—it’s actually defined as an argument type that can use an expression as its source. Expressions are evaluated at runtime to yield a result, and it is this textual result