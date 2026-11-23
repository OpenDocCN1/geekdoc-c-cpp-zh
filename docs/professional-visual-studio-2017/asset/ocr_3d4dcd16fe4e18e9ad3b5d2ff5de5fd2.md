topmost parent page and a ScriptManagerProxy control to all child pages.

After you add the ScriptManager control, you can add any other ASP.NET AJAX controls. In this case, add an UpdatePanel control to the web page, as shown in the following code. Notice that TextBox1 is now contained within the UpdatePanel control.

```
<%@ Page Language="vb" AutoEventWireup="false"
    CodeBehind="AjaxSampleForm.aspx.vb"
    Inherits="ASPNetWebApp.AjaxSampleForm" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0
Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" >
<head runat="server">
    <title>ASP.NET AJAX Sample</title>
</head>
<body>
    <form id="form1" runat="server">
        <asp:ScriptManager ID="ScriptManager1" runat="server">
        </asp:ScriptManager>
        <div>
            Select an option:
            <asp:DropDownList ID="DropDownList1" runat="server"
                AutoPostBack="True">
                <asp:ListItem Text="Option 1" Value="Option 1" />
                <asp:ListItem Text="Option 2" Value="Option 2" />
                <asp:ListItem Text="Option 3" Value="Option 3" />
            </asp:DropDownList>
            <br />
            Option selected:
            <asp:UpdatePanel ID="UpdatePanel1" runat="server">
                <ContentTemplate>
                    <asp:TextBox ID="TextBox1" runat="server">
                    </asp:TextBox>
                </ContentTemplate>
                <Triggers>
                    <asp:AsyncPostBackTrigger
                        ControlID="DropDownList1"
                        EventName="SelectedIndexChanged" />
                </Triggers>
            </asp:UpdatePanel>
        </div>
    </form>
</body>
```