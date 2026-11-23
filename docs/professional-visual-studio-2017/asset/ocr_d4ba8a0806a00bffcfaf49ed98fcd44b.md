# FIGURE 24-4

The functionality of the Next and Previous buttons is implemented in the Click event handler for those buttons. Add the following code to the code-behind file and make sure that the Click event is connected to it from within XAML.

# VB

```
Private Sub Previous_Click(ByVal sender As Object,
    ByVal e As RoutedEventArgs) _
    Dim customerViewSource As
    System.Windows.Data.CollectionViewSource = _
    CType(Me.FindResource("customerViewSource"), _
    System.Windows.Data.CollectionViewSource)
    If (customerViewSource.View.CurrentPosition > 0) Then
    customerViewSource.View.MoveCurrentToPrevious()
    End If
End Sub

Private Sub Previous_Click(ByVal sender As Object,
    ByVal e As RoutedEventArgs) _
    Dim cRMDataSet As Quick_CRM.CRMDataSet = _
    CType(Me.FindResource("cRMDataSet"),
    Quick_CRM.CRMDataSet)
    Dim customerViewSource As
    System.Windows.Data.CollectionViewSource = _
    CType(Me.FindResource("customerViewSource"), _
    System.Windows.Data.CollectionViewSource)
    If (customerViewSource.View.CurrentPosition <
    cRMDataSet.Customer.Count - 1) Then
    customerViewSource.View.MoveCurrentToNext()
    End If
End Sub
```

# C#

```
private void Previous_Click(object sender, RoutedEventArgs e)
    System.Windows.Data.CollectionViewSource
    customerViewSource =
    ((System.Windows.Data.CollectionViewSource)
    (this.FindResource("customerViewSource")));
    if (customerViewSource.View.CurrentPosition > 0)
    customerViewSource.View.MoveCurrentToPrevious();
}
```