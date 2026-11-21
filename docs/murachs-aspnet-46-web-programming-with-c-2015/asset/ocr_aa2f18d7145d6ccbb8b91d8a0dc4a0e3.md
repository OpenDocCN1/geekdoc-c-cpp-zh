# The code-behind file for the master page

```
public partial class Site : System.Web.UI.MasterPage
{
    public string HeaderText
    {
        set { lblPageHeader.Text = value; }
    }

    protected void Page_Load(object sender, EventArgs e)
    {
        if (lblDaysUntilHalloween != null)
        {
            int daysUntil = DaysUntilHalloween();
            switch (daysUntil) {
            case 0:
                lblDaysUntilHalloween.Text = "Happy Halloween!";
                break;
            case 1:
                lblDaysUntilHalloween.Text = "Tomorrow is Halloween!";
                break;
            default:
                lblDaysUntilHalloween.Text =
                $"There are only {daysUntil} days until Halloween!";
                break;
            }
        }
    }

    private int DaysUntilHalloween()
    {
        DateTime today = DateTime.Today;
        DateTime halloween = new DateTime(today.Year, 10, 31);
        if (today > halloween) halloween = halloween.AddYears(1);
        TimeSpan span = halloween - today;
        return span.Days;
    }
}
```

# Description

+   - Most events for the content page are raised before the corresponding events for the master page. Similarly, events for a content page’s controls are raised before events for the master page’s controls.
+   - Content pages also have a Page Load Completed event that is raised after the Page Load events for the content and master page have fired.
+   - This master page exposes a public property that lets the content pages set the text of the label inside the h1 element.
+   - The Load event of this master page is used to display the number of days until Halloween in the label in the footer. However, because the label is default content that can be overridden, the code first checks to make sure the label is there.