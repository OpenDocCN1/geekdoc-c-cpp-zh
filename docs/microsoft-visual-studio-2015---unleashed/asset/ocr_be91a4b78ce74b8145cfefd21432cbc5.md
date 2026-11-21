```
```csharp
[Export(typeof(IWpfTextViewCreationListener))]
[ContentType("text")]
[TextViewRole(PredefinedTextViewRoles.Document)]
internal sealed class PurpleBoxAdornmentFactory : IWpfTextViewCreationListener
{
    // <summary>
    // Defines the adornment layer for the scarlet adornment. This layer is ordered
    // after the selection layer in the Z-order
    // </summary>
    [Export(typeof(AdornmentLayerDefinition))]
    [Name("viewportAdornment1")]
    [Order(After = PredefinedAdornmentLayers.Caret)]
    [TextViewRole(PredefinedTextViewRoles.Document)]
    public AdornmentLayerDefinition editorAdornmentLayer = null;

    // <summary>
    // Instantiates a ViewportAdornment1 manager when a textView is created.
    // </summary>
    // <param name="textView">The <see cref="IWpfTextView"/> upon which the
    // adornment should be placed</param>
    public void TextViewCreated(IWpfTextView textView)
    {
        new ViewportAdornment1(textView);
    }
}
```
```