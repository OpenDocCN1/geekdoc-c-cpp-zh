```
btnTest->Location =
    :Point(Width - btnTest->Width - 10,
    btnOK->Bottom + 10);
btnTest->add_Click(new EventHandler(this, Test_Click));
```

```
// Create the application icon.
:Icon* MyIcon = new ::Icon("Icon1.ICO");
```

```
// Configure the form.
Text = "Simple Dialog Box Example";
FormBorderStyle = FormBorderStyle::FixedDialog;
StartPosition = FormStartPosition::CenterScreen;
Icon = MyIcon;
AcceptButton = btnOK;
Controls->Add(btnOK);
Controls->Add(btnTest);
}
```

```
void SimpleDialog::OK_Click(Object* sender, EventArgs* e)
{
    // Exit the application.
    Close();
}
```

```
void SimpleDialog::Test_Click(Object* sender, EventArgs* e)
{
    // Display a message.
    MessageBox::Show("This is a test message.",
        "Test Message",
        MessageBoxButtons::OK,
        MessageBoxIcon::Information);
}
```

```
// This is the entry point for this application
int _tmain(void)
{
    // Create a form instance.
    Sample::SimpleDialog *Dialog;
    Dialog = new Sample::SimpleDialog();
```