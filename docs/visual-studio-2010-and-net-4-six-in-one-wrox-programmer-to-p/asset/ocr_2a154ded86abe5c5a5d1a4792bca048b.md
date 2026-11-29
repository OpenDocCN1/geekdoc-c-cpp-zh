The EditorSample.aspx page of the sample project provides an example of using the Editor control. You can edit your content in the editor, and, by clicking the Submit button, you can post it back to display the content on the page. Figure 20-16 shows this example in action.

![](bbox=[0.15, 0.2, 0.75, 0.61])

FIGURE 20-16: EditorSample.aspx in action

Although you can see a complex UI with toolbars and lots of buttons, the source code declaring the page is really simple, as shown in Listing 20-16.

```
LISTING 20-16: EditorSample.aspx

<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="EditorSample.aspx.cs"
   Inherits="ActControlSamples.EditorSample" %>

<%@ Register Assembly="AjaxControlToolkit"
   Namespace="AjaxControlToolkit.Toolkit.HTML.Editor"
   TagPrefix="asp" %>

<%@ Register Assembly="AjaxControlToolkit"
   Namespace="AjaxControlToolkit"
   TagPrefix="asp" %>

continues
```