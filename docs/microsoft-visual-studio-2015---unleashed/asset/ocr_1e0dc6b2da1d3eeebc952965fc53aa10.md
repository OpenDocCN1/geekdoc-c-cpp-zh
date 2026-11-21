```
Public Sub UpdateEmployee()
    'do work to update employee ...

    'raise event to notify subscribers of update
    RaiseEvent EmployeeUpdatedCustomEvent(Me, _
        New EmployeeUpdatedEventArgs(Me.Id))
End Sub
```