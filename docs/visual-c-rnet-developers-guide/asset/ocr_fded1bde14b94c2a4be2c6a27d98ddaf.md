```
// SimpleDialog
//
this.AutoScaleBaseSize = new System.Drawing.Size(5, 13);
this.ClientSize = new System.Drawing.Size(266, 237);
this.Controls.AddRange(new System.Windows.Forms.Control[] {
    this.btnTest,
    this.btnOK});
this.Icon =
    ((System.Drawing.Icon)(resources.GetObject("$this.Icon")));
this.Name = "SimpleDialog";
this.Text = "Form1";
this.ResumeLayout(false);
}

protected void OK_Click(object sender, System.EventArgs e)
{
    this.Close();
}

protected void Test_Click(object sender, System.EventArgs e)
{
    MessageBox.Show(this, "This is a test message.",
        "Test Message",
        MessageBoxButtons.OK,
        MessageBoxIcon.Information);
}

// <summary>
// The main entry point for the application.
// </summary>
public static void Main(string[] args)
{
    Application.Run(new SimpleDialog());
}
}
```