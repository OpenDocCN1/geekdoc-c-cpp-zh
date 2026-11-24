directly. That's why Controls doesn't work and you have to opt for the actual container of the template. The following code shows how to populate the content template programmatically:

```
public partial class _Default : System.Web.UI.Page
{
    private Label Label1;

    protected void Page_Load(object sender, EventArgs e)
    {
        var updatePanel = new UpdatePanel();
        updatePanel.ID = "UpdatePanel1";

        // Define the button
        var button1 = new Button();
        button1.ID = "Button1";
        button1.Text = "What time is it?";
        button1.Click += new EventHandler(Button1_Click);

        // Define the literals
        var lit = new LiteralControl("<br>");

        // Define the Label
        var label1 = new Label();
        label1.ID = "Label1";
        label1.Text = "{time}";

        // Link controls to the UpdatePanel
        updatePanel.ContentTemplateContainer.Controls.Add(button1);
        updatePanel.ContentTemplateContainer.Controls.Add(lit);
        updatePanel.ContentTemplateContainer.Controls.Add(label1);

        // Add the UpdatePanel to the list of form controls
        this.Form.Controls.Add(updatePanel1);
    }

    protected void Button1_Click(object sender, EventArgs e)
    {
        Label1.Text = DateTime.Now.ToShortTimeString();
    }
}
```

You can add an UpdatePanel control to the page at any time in the life cycle. Likewise, you can add controls to an existing panel at any time. However, you can't set the content template programmatically past the page's PreInit event.

# Master Pages and Updatable Regions

You can safely use UpdatePanel controls from within master pages. Most of the time, the use of updatable panels is easy and seamless. There are a few situations, though, that deserve a bit of further explanation.