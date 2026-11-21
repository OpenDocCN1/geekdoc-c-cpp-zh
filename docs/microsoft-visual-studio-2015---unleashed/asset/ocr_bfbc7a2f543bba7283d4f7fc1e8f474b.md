```
return true;
}
else
{
    return false;
}
}
```

# VB

![](bbox=[0.117, 0.211, 0.396, 0.226])

```
Public Function IsValid2() As Boolean
    If Me.Name?.Length > 0 AndAlso
        Me.EmpId?.Length > 0 Then

        Return True

    Else
        Return False
    End If
End Function
```

# Note

The ?. operator is referred to as the Elvis operator because you can see two dots for the eyes and the question mark as a swoop of hair.

The null-conditional operator cleans up code in other ways. For instance, when you trigger events, you are forced to copy the variable and check for null. This can now be written as a single line. The following code shows both the old way and the new way of writing code to trigger events in C#.

# C#

![](bbox=[0.117, 0.598, 0.396, 0.613])

```
//trigger event, old model
{
    var onSave = OnSave;
    if (onSave != null)
    {
        onSave(this, args);
    }
}

//trigger event using null-conditional operator
{
    OnSave?.Invoke(this, args);
}
```

# ReadOnly Auto Properties

Auto properties have been a great addition to .NET development. They simplify the old method of coding properties using a local variable and a full implementation of get and set. See “Creating an Automatically Implemented Property” in the later section “Language Features.”