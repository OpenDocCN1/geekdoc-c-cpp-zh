```
context = New PubEntities(ServiceUri)

InitializeList()
End Sub
```

```
Private Sub RefreshButton_Click(ByVal sender As System.Object,
ByVal e As System.EventArgs) Handles RefreshButton.Click
'retrieve the list of authors
'and updates the list
InitializeList()
End Sub
```

```
Private Sub InitializeList()
Me.AuthorsList.Items.Clear()

Dim authors = From a In context.authors
Where a.state = "CA"
Order By a.city Select a

For Each author In authors
Me.AuthorsList.Items.Add(author)
Next
End Sub
```

```
Private Sub ClearButton_Click(ByVal sender As System.Object,
ByVal e As System.EventArgs) Handles ClearButton.Click
isNew = True
Au_fnameTextBox.Text = String.Empty
Au_lnameTextBox.Text = String.Empty
PhoneTextBox.Text = String.Empty
AddressTextBox.Text = String.Empty
CityTextBox.Text = String.Empty
StateTextBox.Text = String.Empty
ZipTextBox.Text = String.Empty
ContractCheckBox.Checked = False
End Sub
```

```
Private Sub Field_TextChanged(ByVal sender As Object,
ByVal e As System.EventArgs) _
Handles ZipTextBox.TextChanged, _
StateTextBox.TextChanged, _
PhoneTextBox.TextChanged, _
AddressTextBox.TextChanged, _
CityTextBox.TextChanged, _
Au_lnameTextBox.TextChanged, _
Au_fnameTextBox.TextChanged, _
isDirty = True
End Sub
```

```
Private Sub SaveButton_Click(ByVal sender As System.Object,
ByVal e As System.EventArgs) Handles SaveButton.Click
Dim selectedAuthor As author = Nothing

If isNew Then
saving a new entity
selectedAuthor = New author
ElseIf isDirty Then
'updating an existing entity
selectedAuthor = Me.AuthorsList.SelectedItem
End If
'update fields
```