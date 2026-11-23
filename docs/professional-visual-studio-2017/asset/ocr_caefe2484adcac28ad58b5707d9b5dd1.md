Project dialog, whereas the item templates appear in the Add New Item dialog.

# Item Template

Although you can build a project item template manually, it is much quicker to create one from an existing project item and make changes as required. This section begins by looking at an item template — in this case a ViewModel class that supports the INotifyPropertyChanged interface.

To begin, create a new class library application (using your language of choice) called ViewModelTemplate. Rename the Class1.cs file that is included in the project to ViewModel.cs. Then modify the code in the file so that it looks like the following.

# VB

```
Imports System.ComponentModel

Namespace ViewModelTemplate
    ''' <summary>
    ''' The $safeitemrootname$ class.
    ''' </summary>
    Public Class ViewModel
        Implements INotifyPropertyChanged

        ''' <summary>
        ''' Raised when a property value changes.
        ''' </summary>
        Public Event PropertyChanged As
            PropertyChangedEventHandler _
            Implements INotifyPropertyChanged.PropertyChanged

        ''' <summary>
        ''' Raises the property changed event.
        ''' </summary>
        ''' <param name="propertyName">Name of the property.</param>
        Private Sub NotifyPropertyChanged(propertyName As String)
            RaiseEvent PropertyChanged(Me, New
                PropertyChangedEventArgs(propertyName))
        End Sub
    End Class
End Namespace
```