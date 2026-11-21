![](bbox=[0.12, 0.07, 0.88, 0.48])

FIGURE 22.14 An Outlook form region at runtime.

# Runtime Events

Outlook form regions are physically created using a factory pattern. This means they aren't “newed up” via simple instantiation as we did in the earlier Word task pane example. The form region factory code is located in its code-behind class (called, by default, FormRegion1.cs, but this would obviously change depending on how you have named the project item). In this code file, you find a code region labeled Form Region Factory. And that region contains an important event: FormRegionInitializing. It is within the context of this event that you place any code that should be executed when the form region first loads. Again, in this example, this takes place whenever an email item is displayed.

Click here to view code image

```
#region Form Region Factory
[Microsoft.Office.Tools.Outlook.
FormRegionMessageClass
(Microsoft.Office.Outlook.
FormRegionMessageClassAttribute.Note)]
[Microsoft.Office.Tools.Outlook.FormRegionName
("OutlookAddIn2.FormRegion1")]
public partial class FormRegion1Factory
{
    //Occurs before the form region is
    initialized.
    //To prevent the form region from
```