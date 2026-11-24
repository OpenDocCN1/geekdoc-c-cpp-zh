
## What are the feasible values for ClientTarget?

In general, ClientTarget gets a string that refers to a user agent string. However, the root web.config configuration file defines a couple of default aliases that you can use as shorthand for common user-agent strings: uplevel and downlevel.

The uplevel alias specifies browser capabilities equivalent to Internet Explorer 6, whereas the downlevel alias refers to the capabilities of older browsers that do not support client script. You can define additional aliases in the clientTarget section of the application-level web.config file. (See Chapter 3, “ASP.NET Configuration.”)

## Validation Groups

By default, control validation occurs in an all-or-nothing kind of way. For example, if you have a set of input and validation controls and two buttons on the form, clicking either button will always validate all controls. In other words, there’s no way to validate some controls when one button is clicked and some others when the other button is clicked.

The CausesValidation property on button controls allows you to disable validation on a button, but that is not the right point here. What would be desirable is the ability to perform validation on a group of controls. This is exactly what the ValidationGroup property provides. The property is available on validators, input controls, and button controls.

Using the ValidationGroup property is simple: just define it for all the validation controls that you want to group together, and then assign the same name to the ValidationGroup property of the button that you want to fire the validation. Here’s an example:

```
<asp:TextBox runat="server" id="TextBox1" />
<asp:RequiredFieldValidator runat="server"
ValidationGroup="Group1"
ControlToValidate="TextBox1"
ErrorMessage="TextBox1 is mandatory" />
<asp:TextBox runat="server" id="TextBox2" />
<asp:RequiredFieldValidator runat="server"
ValidationGroup="Group2"
ControlToValidate="TextBox2"
ErrorMessage="TextBox2 is mandatory" />
<asp:Button runat="server" Text="Check Group1"
ValidationGroup="Group1" />
<asp:Button runat="server" Text="Check Group2"
ValidationGroup="Group2" />
```

The two RequiredFieldValidator controls belong to distinct validation groups—Group1 and Group2. The first button validates only the controls defined within Group1; the second button takes care of the input associated with Group2. In this way, the validation process can be made as granular as needed.

Important The ValidationGroup property can also be defined optionally on input controls. This is required only if you use the CustomValidator control as a way to check whether a given input control belongs to the right validation group. Unlike other validators, the CustomValidator control, in fact, is not strictly bound to a specific control.

Validation groups are well reflected on the server-side, where the Validate method of the Page class features an overload that lets you select the group according to which the page must be validated.

## Dealing with Validation in Cross-Page Posts

Validation groups are especially helpful when combined with cross-page postbacks. As you saw earlier in the chapter, a cross-page postback allows a button to post the contents of the current form to another page, in a way overriding the single-form model of ASP.NET. In a cross-page posting scenario, what if the original page contains validators? Imagine a page with a text box whose value is to be posted to another page. You don't want the post to occur if the text box is empty. To obtain this behavior, you add a RequiredFieldValidator control and bind it to the text box:

```asp
<asp:TextBox ID="Keyword" runat="server" />
<asp:RequiredFieldValidator ID="Validator1" runat="server"
    ControlToValidate="Keyword" Text="..." />
<asp:Button ID="Button1" runat="server" Text="Search ..."
    OnClick="Button1_Click" PostBackUrl="doSearch.aspx" />
```

As expected, when you click the button the page won't post if the text box is empty; and an asterisk (plus an optional message) is displayed to mark the error. This is because RequiredFieldValidator benefits the client-side capabilities of the browser and validates the input controls before proceeding with the post. Hence, in the case of empty text boxes, the button doesn't even attempt to make the post.

Is that all, or is there more to dig out?

Let's work with a CustomValidator control, which instead requires that some server-side code be run to check the condition. Can you imagine the scenario? You're on, say, crosspage.aspx and want to reach doSearch.aspx; to make sure you post only under valid conditions, though, you first need to make a trip to crosspage.aspx to perform some validation. Add this control, write the server-side handler in crosspage.aspx, and put a breakpoint in its code:

```asp
<asp:CustomValidator ID="CustomValidator1" runat="server"
    Text="**"
    ControlToValidate="Keyword"
    OnServerValidate="EnsureValidKeywords" />
```

Debugging this sample page reveals that posting to another page is a two-step operation. First, a classic postback is made to run any server-side code registered with the original page (for example, server-side validation code or code associated with the click of the button). Next, the cross-page call is made to reach the desired page:

```csharp
void EnsureValidKeywords(Object source, ServerValidateEventArgs args)
{
    args.IsValid = false;
    if (String.Equals(args.Value, "Dino"))
        args.IsValid = true;
}
```

The preceding code sets the page's IsValid property to false if the text box contains anything other than "Dino". However, this fact alone doesn't prevent the transition to the target page. In other words, you could still have invalid input data posted to the target page.

Fortunately, this issue has an easy workaround, as shown in the following code:

```csharp
if (!PreviousPage.IsValid)
{
    Response.Write("Sorry, the original page contains invalid input.");
    Response.End();
    return;
}
```

In the target page, you test the IsValid property on the PreviousPage property and terminate the request in the case of a negative answer. However, to avoid a server request and, worse yet, a page transition, you can add a client check to the CustomValidator control:

```xml
<asp:CustomValidator ID="CustomValidator1" runat="server"
    Text="*"
    ControlToValidate="Keyword"
    ClientValidationFunction="EnsureValidKeywords"
    OnServerValidate="EnsureValidKeywords" />
```

Here's a possible implementation of the JavaScript function:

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

## Working with Wizards

An input form is used to collect data from users. However, it is not unusual that the amount of data to be collected is quite large and dispersed. In these cases, a single form is hardly the right solution. A wizard is a sequence of related steps, each associated with an input form and a user interface.

Wizards are typically used to break up large forms to collect user input. Users move through the wizard sequentially, but they are normally given a chance to skip a step or jump back to modify some of the entered values. A wizard is conceptually pretty simple, but implementing it over HTTP connections can be tricky. In ASP.NET, you have a readymade server control—the Wizard control—that automates many of the tasks.

### An Overview of the Wizard Control

The Wizard control supports both linear and nonlinear navigation. It allows you to move backward to change values and skip steps that are unnecessary because of previous settings or because users don't want to fill in those fields. Like many other ASP.NET controls, the Wizard control supports themes, styles, and templates.

Wizard is a composite control and automatically generates some constituent controls, such as navigation buttons and panels. As you'll see in a moment, the programming interface of the control has multiple templates that provide for in-depth customization of the overall user interface. The control also guarantees that state is maintained no matter where you move—backward, forward, or to a particular page. All the steps of a wizard must be declared within the boundaries of the same Wizard control. In other words, the wizard must be self-contained and not provide page-to-page navigation.

### Structure of a Wizard

As shown in Figure 9-7, a wizard has four parts: a header, view, navigation bar, and sidebar.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_419_0.png)

FIGURE 9-7 The four parts of a Wizard control.
