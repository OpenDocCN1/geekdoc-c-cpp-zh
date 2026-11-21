![](bbox=[0.04, 0.07, 0.91, 0.55])

Figure 17.6 : Workflow with exception handling

# (I) What is the use of XOML files?

Twist : How can we serialize workflows?

Windows Workflow Foundation gives developers a declarative way to create workflows by using XAML. See WPF chapter for more details about XAML. These markup files are stored with XOML (Extensible Object Markup Language) extension. In the below snapshot you can see Workflow1.xoml file created by designer. Markupfile can also have code behind. The whole concept of having code behind for XOML file is to separate the presentation from logic.

In the below code snapshot we have made a simple XOML sample. Below is the explanation number wise :

+   - 1 - In order to create a XOML file you need to add sequential workflow with separation. Which means that XOML file will be created with a behind code.
+   - 2 - Currently we have two activity code3 and code1. Below is the XOML file contents

```
<?Mapping XmlNamespaces="ComponentModel"
ClrNamespace="System.Workflow.ComponentModel"
Assembly="System.Workflow.ComponentModel" ?>
```