```
private void OnShowBook(object sender, ExecutedRoutedEventArgs e)
{
    var bookUI = new BookUI();
    bookUI.DataContext = new Book
    {
        Title = "Professional C# 4 and .NET 4",
        Publisher = "Wrox Press",
        Isbn = "978-0-470-50225-9"
    };
    this.tabControl1.SelectedIndex =
        this.tabControl1.Items.Add(
            new TabItem { Header = "Book*", Content = bookUI });
}
```

After starting the application, you can see the bound data, as shown in Figure 36-7.

To see two-way binding in action (changes to the input of the WPF element are reflected inside the CLR object), the Click event handler of the button in the user control, the OnShowBook method, is implemented. When implemented, a message box pops up to show the current title and ISBN number from the book1 object. Figure 36-8 shows the output from the message box after a change to the input was made during runtime (code file BooksDemo/BookUC.xaml.cs):

![](bbox=[0.56, 0.25, 0.93, 0.45])

```
private void OnShowBook(object sender, RoutedEventArgs e)
{
    Book theBook = this.DataContext as Book;
    if (theBook != null)
    {
        MessageBox.Show(theBook.Title, theBook.Isbn);
    }
}
```

![](bbox=[0.76, 0.46, 0.95, 0.58])

# Change Notification

With the current two-way binding, the data is read from the object and written back. However, if data is not changed by the user, but is instead changed directly from the code, the UI does not receive the change information. You can easily verify this by adding a button to the user control and implementing the Click event handler OnChangeBook (XAML file BooksDemo/BookUC.xaml):

```
<StackPanel Grid.Row="3" Grid.Column="0" Grid.ColumnSpan="2"
            Orientation="Horizontal" HorizontalAlignment="Center">
    <Button Content="Show Book" Margin="5" Click="OnShowBook" />
    <Button Content="Change Book" Margin="5" Click="OnChangeBook" />
</StackPanel>
```

Within the implementation of the handler, the book inside the data context is changed but the user interface doesn't show the change (code file BooksDemo/BookUC.xaml.cs):

```
private void OnChangeBook(object sender, RoutedEventArgs e)
{
    Book theBook = this.DataContext as Book;
    if (theBook != null)
    {
        theBook.Title = "Professional C# 5";
        theBook.Isbn = "978-0-470-31442-5";
    }
}
```