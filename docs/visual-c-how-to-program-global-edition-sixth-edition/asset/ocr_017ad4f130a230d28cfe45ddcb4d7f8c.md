The web page that's displayed contains basic information about the control's class. In the left column of the page are several links to more information about the class—Button Methods, Button Properties, Button Events and Button Constructor. Each link displays a subset of the class's members. Click the link to the list of events for that control (Button Events in this case) to display the supported events for that control.

Next, click the name of an event to view its description and examples of its use. We selected the C1Click event to display the information in Fig. 14.10. The C1Click event is a member of class Control1, an indirect base class of class Button. The Remarks section of the page discusses the details of the selected event. Alternatively, you could use the Object Browser to look up this information in the System.Windows.Forms namespace. The Object Browser shows only the members originally defined in a given class. The C1Click event is originally defined in class Control1 and inherited into Button. For this reason, you must look at class Control1 in the Object Browser to see the documentation for the C1Click event. See Section 10.11 for more information regarding the Object Browser.

![](bbox=[0.15, 0.38, 0.9, 0.75])

# Fig. 14.10 | Click event details.

# 14.4 Control Properties and Layout

This section overviews properties that are common to many controls. Controls derive from class Control1 (namespace System.Windows.Forms). Figure 14.11 lists some of class Control1's properties and methods. The properties shown here can be set for many controls. For example, the Text property specifies the text that appears on a control. The location of this text varies depending on the control. In a Form, the text appears in the title bar, but the text of a Button appears on its face.