If specified, the client validation function takes a mandatory signature and looks like this:

```
function CheckMembership(source, arguments)
{
   ...
}
```

The _source_ argument references the HTML tag that represents the validator control—usually, a `<span>` tag. The _arguments_ parameter references an object with two properties, _IsValid_ and _Value_. The Value property is the value stored in the input control to be validated. The _IsValid_ property must be set to _false_ or _true_ according to the result of the validation.

The _CustomValidator_ control is not associated in all cases with a single input control in the current naming container. For this type of validator, setting the _ControlToValidate_ property is not mandatory. For example, if the control has to validate the contents of multiple input fields, you simply do not set the _ControlToValidate_ property and the _arguments.Value_ variable evaluates to the empty string. In this case, you write the validation logic so that any needed values are dynamically retrieved. With client-side script code, this can be done by accessing the members of the document’s form, as shown in the following code:

```
function CheckMembership(source, arguments)
{
   // Retrieve the current value of the element
   // with the specified ID
   var membership = document.getElementById("membership").value;
   ...
}
```

Warning Setting only a client-side validation code opens a security hole because an attacker could work around the validation logic and manage to have invalid or malicious data sent to the server. By defining a server event handler, you have one more chance to validate data before applying changes to the back-end system.

To define a server-side handler for a custom validator, use the _ServerValidate_ event:

```
void ServerValidation(object source, ServerValidateEventArgs e)
{
   ...
}
```

The _ServerValidateEventArgs_ structure contains two properties—_IsValid_ and _Value_—with the same meaning and goal as in the client validation function. If the control is not bound to a particular input field, the _Value_ property is empty and you retrieve any needed value using