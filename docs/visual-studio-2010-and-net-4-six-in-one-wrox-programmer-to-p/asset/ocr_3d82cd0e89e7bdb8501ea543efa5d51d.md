# LISTING 20-18: CustomEditor.cs

```
using AjaxControlToolkit.HTMLEditor;
using ToolbarButton = AjaxControlToolkit.HTMLEditor.ToolbarButton;

namespace ActControlSamples
{
    public class CustomEditor : Editor
    {
        protected override void FillTopToolbar()
        {
            TopToolbar.Buttons.Add(new ToolbarButton.Undo());
            TopToolbar.Buttons.Add(new ToolbarButton.Redo());
            TopToolbar.Buttons.Add(new ToolbarButton.HorizontalSeparator());
            TopToolbar.Buttons.Add(new ToolbarButton.Bold());
            TopToolbar.Buttons.Add(new ToolbarButton.Italic());
            TopToolbar.Buttons.Add(new ToolbarButton.Underline());
            TopToolbar.Buttons.Add(new ToolbarButton.StrikeThrough());
            TopToolbar.Buttons.Add(new ToolbarButton.JustifyLeft());
            TopToolbar.Buttons.Add(new ToolbarButton.JustifyCenter());
            TopToolbar.Buttons.Add(new ToolbarButton.JustifyRight());
            TopToolbar.Buttons.Add(new ToolbarButton.HorizontalSeparator());
            TopToolbar.Buttons.Add(new ToolbarButton.Cut());
            TopToolbar.Buttons.Add(new ToolbarButton.Copy());
            TopToolbar.Buttons.Add(new ToolbarButton.PasteText());
        }

        protected override void FillBottomToolbar()
        {
        }
    }
}
```

Code file [CustomEditor.cs] available for download at Wrox.com

The AjaxControlToolkit.HTMLEditor .ToolbarButton class has several nested classes representing editor buttons on the toolbar. With overriding of the FillTopToolbar and FillBottomToolbar methods, you can define your own tools — and you can constrain the functionality of your editor.

The CustomEditor class keeps the bottom toolbar empty, and so allows you to use only the Design edit panel. The top toolbar contains only font formatting buttons. Figure 20-17 shows this custom editor in action.

![](bbox=[0.56, 0.65, 0.92, 0.93])

FIGURE 20-17: Customized Editor control in action