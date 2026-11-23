```
Public Sub MakeMeOwned(frmOwner As Form)
    Me.Owner = frmOwner
End Sub
```

Because this technique requires a reference to the owner inside the owned form, it is not used as often as using the AddOwnedForm method in the owner form.

# OwnedForms Collection

The owner form can access its collection of owned forms with the OwnedForms property. Here is code to loop through the forms owned by a form:

```
Dim frmOwnedForm As Form
For Each frmOwnedForm In Me.OwnedForms
    Console.WriteLine(frmOwnedForm.Text)
Next
```

Code snippet from StartForm

The owner form can remove an owned form with the RemoveOwnedForm property. This could be done in a loop like the previous example, with code like the following:

```
Dim frmOwnedForm As Form
For Each frmOwnedForm In Me.OwnedForms
    Console.WriteLine(frmOwnedForm.Text)
    Me.RemoveOwnedForm(frmOwnedForm)
Next
```

Code snippet from StartForm

This loop would cause an owner form to stop owning all of its slaved forms. Note that those “deslaved” forms would not be unloaded, they would simply no longer be owned.

# Making Forms Transparent and Translucent

Windows Forms offers advanced capabilities to make forms translucent, or parts of a form transparent. You can even change the entire shape of a form.

# The Opacity Property

The opacity property measures how opaque or transparent a form is. A value of 0 percent makes the form fully transparent. A value of 100 percent makes the form fully visible. Any value greater than 0 and less than 100 makes the form partially visible, as if it were a ghost. Note that an opacity value of 0 percent disables the capability to click the form.

Very low levels of opacity, in the range of 1 or 2 percent, make the form effectively invisible, but still allow the form to be clickable. This means that the opacity property has the potential to create mischievous applications that sit in front of other applications and “steal” their mouse clicks and other events.

> Percentage values are used to set opacity in the Properties window, but if you want to set the opacity property in code, you must use values between 0 and 1 instead, with 0 equivalent to 0 percent and 1 equivalent to 100 percent.

Tool and dialog windows that should not completely obscure their background are one example of a usage for Opacity. Setting expiration for a “free trial” by gradually fading out the application’s user interface is another.