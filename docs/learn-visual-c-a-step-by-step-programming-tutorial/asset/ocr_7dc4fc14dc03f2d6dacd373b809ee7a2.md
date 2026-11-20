+   textBox1:
+   Name txtPassword
+   Font Size 14
+   PasswordChar *
+   Tag [Whatever you choose as a password]
+   Text [Blank]

Your form should now look like this:

![](bbox=[0.31, 0.21, 0.68, 0.39])

+   4. Use the following code in the btnValid Click event.

```
private void btnValid_Click(object sender, EventArgs e) {
 // This method checks the input password
 DialogResult response;
 if (txtPassword.Text ==
 Convert.ToString(txtPassword.Tag))
 {
 // If correct, display message box
 MessageBox.Show("You've passed security!", "Access Granted",
 MessageBoxButtons.OK, MessageBoxIcon.Exclamation); }
 else
 {
 // If incorrect, give option to try again
 response = MessageBox.Show("Incorrect password", "Access Denied",
 MessageBoxButtons.RetryCancel, MessageBoxIcon.Error); if (response == DialogResult.Retry)
 {
 txtPassword.SelectionStart = 0;
 txtPassword.SelectionLength = txtPassword.Text.Length; }
 else
 {
 this.Close();
 }
}
```