# LISTING 20-10 (continued)

```
<td>
    <asp:Label ID="DescriptionLabel" runat="server" Text="" />
</td>
</tr>
</table>
</ContentTemplate>
<asp:TabPanel>
    <asp:TabPanel ID="PhotoPanel" HeaderText="Photo" runat="server">
    <ContentTemplate>
        <asp:Image ID="Photo" runat="server"
            Height="128px" Width="128px" />
        <br />
    </ContentTemplate>
</asp:TabPanel>
</asp:TabContainer>
```

Code file [TabContainerSample.aspx] available for download at Wrox.com

You can embed zero, one, or more TabPanel control instances into a TabContainer. Each TabPanel can define a number of child controls within its <ContentTemplate> element. You can also catch the event when the active tab has been changed. Listing 20-11 shows the code belonging to TabContainerSample.aspx.

# LISTING 20-11: TabContainerSample.aspx.cs

```
using System;
using System.Web.UI;
using System.Web.UI.WebControls;

namespace ActnControlSamples
{
    public partial class TabContainerSample : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
        }

        protected void ExpertList_SelectedIndexChanged(object sender, EventArgs e)
        {
            var fields = ExpertList.SelectedValue.Split('$');
            var explabel =
                Page.FindControl("TabContainer1$DataPanel$ExpertiseLabel") as Label;
            explabel.Text = fields[0];
            var photo =
                Page.FindControl("TabContainer1$DataPanel$DescriptionLabel") as Label;
            descrLabel.Text = fields[1];
            var photo =
                Page.FindControl("TabContainer1$PhotoPanel$Photo") as Image;
            photo.ImageUrl = "/Photos/" + fields[2] + ".png";
        }
    }
}
```