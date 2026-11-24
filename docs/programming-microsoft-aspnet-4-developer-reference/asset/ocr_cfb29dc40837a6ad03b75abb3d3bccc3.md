Debugging this sample page reveals that posting to another page is a two-step operation. First, a classic postback is made to run any server-side code registered with the original page (for example, server-side validation code or code associated with the click of the button). Next, the cross-page call is made to reach the desired page:

```
```csharp
void EnsureValidKeywords(Object source, ServerValidateEventArgs args)
{
    args.IsValid = false;
    if (String.Equals(args.Value, "Dino"))
        args.IsValid = true;
}
```
```

The preceding code sets the page's IsValid property to false if the text box contains anything other than "Dino". However, this fact alone doesn't prevent the transition to the target page. In other words, you could still have invalid input data posted to the target page.

Fortunately, this issue has an easy workaround, as shown in the following code:

```
```csharp
if (!PreviousPage.IsValid)
{
    Response.Write("Sorry, the original page contains invalid input.");
    Response.End();
    return;
}
```
```

In the target page, you test the IsValid property on the PreviousPage property and terminate the request in the case of a negative answer. However, to avoid a server request and, worse yet, a page transition, you can add a client check to the CustomValidator control:

```
```xml
<asp:CustomValidator ID="CustomValidator1" runat="server"
    Text="*"
    ControlToValidate="Keyword"
    ClientValidationFunction="EnsureValidKeywords"
    OnServerValidation="EnsureValidKeywords" />
```
```

Here's a possible implementation of the JavaScript function:

```
```html
<script type="text/javascript">
function ensureValidKeywords(source, arguments) {
    arguments.IsValid = false;
    var buf = arguments.Value;
    if (buf == "Dino")
        arguments.IsValid = true;
}
</script>
```
```