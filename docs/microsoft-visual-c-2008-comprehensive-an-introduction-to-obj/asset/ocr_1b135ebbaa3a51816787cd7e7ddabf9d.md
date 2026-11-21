![](bbox=[0.18, 0.11, 0.64, 0.36])

Figure 13-35 Details displayed by unhandled exception window

+   9. Click Quit to close the unhandled exception window.

+   10. To remedy the unhandled NullReferenceException problem, you could take any number of actions. Depending on the application, you might want to do one or more of the following:

+   » Display a message.
+   » Disallow any more button clicks.
+   » End the program.
+   » Reposition the file pointer to the file's beginning so the user can view the records again.

For this example, you will take the first two actions: display a message and disallow further button clicks. Return to Visual Studio and locate the code for the button1_Click() method. Add a try...catch block, as shown in Figure 13-36. Place all the record-handling code

```
```csharp
private void button1_Click(object sender, EventArgs e)
{
    try
    {
        recordin = reader.ReadLine();
        fields = recordin.Split(DELIM);
        invoiceBox.Text = fields[0];
        nameBox.Text = fields[1];
        amountBox.Text = fields[2];
    }
    catch (NullReferenceException)
    {
        label1.Text = "You have viewed\nall the records";
        button1.Enabled = false;
    }
}
```
```

Figure 13-36 The button1_Click() method modified to handle an exception

35 NOTE You learned about exception handling and try...catch pairs in Chapter 9.