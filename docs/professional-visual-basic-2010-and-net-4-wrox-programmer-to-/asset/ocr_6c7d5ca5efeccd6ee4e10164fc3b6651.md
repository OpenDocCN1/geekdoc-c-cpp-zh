The CreateTablesFromModel method creates the tables based on the class you created. It requires that you pass the type of the data context class you created, along with the target URL, to the table storage service and your credentials.

At this point, you're ready to add an interface to the application. In this case, it's a simple DataGrid, with a couple of fields to add new tasks:

```
<%@ Page Language="vb" AutoEventWireup="false" CodeBehind="Default.aspx.vb"
    Inherits="ToDoWeb._Default" %>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Cloud To Do</title>
    <link href="Site.css" rel="stylesheet" type="text/css" />
</head>
<body>
    <form id="form1" runat="server">
    <div id="page">
    <h1>Cloud To-Do</h1>
    <div id="TaskList">
        <asp:GridView ID="TaskGrid" runat="server"
            AutoGenerateColumns="False">
            <Columns>
                <asp:BoundField DataField="Name" HeaderText="Name" />
                <asp:CheckBoxField DataField="IsComplete" HeaderText="Is Complete" />
            </Columns>
        </asp:GridView>
    </div>
    <div id="taskEntry">
        <p><asp:TextBox runat="server" id="TaskField" /></p>
        <p><asp:CheckBox runat="server" ID="CompleteField"
            Text="is complete" TextAlign="Left" /></p>
        <p style="text-align:right"><asp:LinkButton runat="server"
            ID="SaveButton" Text="Insert" /></p>
    </div>
    <div>
        <div id="status">
        <asp:Label runat="server" ID="Message" CssClass="message" />
        </div>
    </div>
    </div>
    </form>
</body>
</html>
```

Code snippet from CloudToDo

The TaskGrid will display the current list of tasks, and the bottom portion of the screen has a TextBox, CheckBox and LinkButton that will be used to define new tasks.

Finally, it's time to add the code that will bolt the user interface to the functionality of the application. Right-click on the Default.aspx page in the Solution Explorer, and select View Code to add the Imports statements and page-level variables to the class:

```
Imports Microsoft.WindowsAzure.ServiceRuntime
Imports Microsoft.WindowsAzure.StorageClient
Imports Microsoft.WindowsAzure
Imports System.Data.Services.Client

Public Class _Default
```