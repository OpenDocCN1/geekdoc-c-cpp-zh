+   2. Double-click the OK button on the form.

The MainWindow.xaml.cs file appears in the Code and Text Editor window, but a new method has been added called ok_Click. Visual Studio automatically generates code to call this method whenever the user clicks the OK button. This is an example of an event. You will learn much more about how events work as you progress through this book.

+   3. Add the following code shown in bold to the ok_Click method:

```
void ok_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("Hello " + userName.Text);
}
```

This is the code that will run when the user clicks the OK button. Do not worry too much about the syntax of this code just yet (just make sure you copy it exactly as shown) because you will learn all about methods in Chapter 3. The interesting part is the MessageBox.Show statement. This statement displays a message containing the text “Hello” with whatever name the user typed into the username text box on the appended form.

+   4. Click the MainWindow.xaml tab above the Code and Text Editor window to display MainWindow in the Design View window again.

+   5. In the lower pane displaying the XAML description of the form, examine the Button element, but be careful not to change anything. Notice that it contains an element called Click that refers to the ok_Click method:

```
<Button Height="23" _ Click="ok_Click" />
```

+   6. On the Debug menu, click Start Without Debugging.

+   7. When the form appears, type your name in the text box and then click OK. A message box appears, welcoming you by name:

![](bbox=[0.23, 0.65, 0.56, 0.84])

+   8. Click OK in the message box.

The message box closes.

+   9. Close the form.