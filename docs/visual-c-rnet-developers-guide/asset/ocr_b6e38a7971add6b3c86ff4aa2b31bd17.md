```
using System.Drawing;
using System.Collections;
using System.ComponentModel;
using System.Windows.Forms;
using System.Data;

/// <summary>
/// Summary description for Form1.
/// </summary>
public class SimpleDialog : System.Windows.Forms.Form
{
    private System.Windows.Forms.Button btnTest;
    private System.Windows.Forms.Button btnOK;
    /// <summary>
    /// Required designer variable.
    /// </summary>
    private System.ComponentModel.Container components;

    public SimpleDialog()
    {
        //
        // Required for Windows Form Designer support
        //
        try
        {
            InitializeComponent();
        }
        catch (Exception e)
        {
        }
    }

    /// <summary>
    /// Clean up any resources being used.
    /// </summary>
    protected override void Dispose( bool disposing )
    {
        if( disposing )
```