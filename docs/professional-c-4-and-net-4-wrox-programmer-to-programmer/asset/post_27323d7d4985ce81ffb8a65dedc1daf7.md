
For starters, create a new empty web site in Visual Studio .NET in the C:\ProCSharp\Chapter40\ directory, and call it PCSWebSite2. Next, add a new Web Form using the default settings and modify the code in the generated Default.aspx file as follows:

```
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="Default" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Meeting Room Booker :: title</title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
    <h1 style="text-align: center;">
    Booker details and set a day to initiate an event.
    </h1>
    </div>
```

code snippet PCSWebSite2/Default.aspx

After the title of the page (which is enclosed in HTML <h1> tags to get large, title-style text), the main body of the form is enclosed in an HTML <table>. You could use a web server control table, but this introduces unnecessary complexity because you are using a table purely for formatting the display, not to make a dynamic UI element. This is an important point to bear in mind when designing Web Forms — don't add web server controls unnecessarily. The table is divided into three columns: the first column holds simple text labels, the second column holds UI fields corresponding to the text labels (input boxes, drop-down lists, and so on), and the third column holds a calendar control for date selection, which spans four rows. The fifth row contains a submission button spanning all columns, and the sixth row contains a Validation Summary control to display error messages, when required (all the other validation controls have Display="None", because they will use this summary for display). Beneath the table is a simple label that you can use to display results for now, before you add database access later:

```
<div style="text-align: center;">
    <table style="text-align: left; border-color: #000000;
    border-width: 2px; background-color: #ff999e;"
    cellspacing="0"
    cellpadding="8" rules="none" width="540">
    <tr>
    <td valign="top">
    Your Name:</td>
    <td valign="top">
    <asp:TextBox ID="NameBox" Runat="server" Width="160px" />
    <asp:RequiredFieldValidator ID="validateName" Runat="server"
    ErrorMessage="You must enter a name."
    ControlToValidate="NameBox" Display="None" />
    </td>
    <td valign="middle" rowspan="4">
    <asp:Calendar ID="calendar" Runat="server" BackColor="White" />
    </td>
    </tr>
    <tr>
    <td valign="top">
    Event Name:</td>
    <td valign="top">
    <asp:TextBox ID="eventBox" Runat="server" Width="160px" />
    <asp:RequiredFieldValidator ID="validateEvent" Runat="server"
    ErrorMessage="You must enter an event name."
    ControlToValidate="eventBox" Display="None" />
    </td>
</tr>
```

Most of the ASP.NET code in this file is remarkably simple, and much can be learned simply by reading through it. Of particular note in this code is the way in which list items are attached to the controls for selecting a meeting room and multiple attendees for the event:

```
<tr>
<td valign='top'>
Meeting Room:</td>
<td valign='top'>
<td valign='top'>
<asp:DropDownList ID='roomList' runat='server' Width='160px'>
<asp:ListItem Value='1'>The Happy Room</asp:ListItem>
<asp:ListItem Value='2'>The Angry Room</asp:ListItem>
<asp:ListItem Value='3'>The Depressing Room</asp:ListItem>
<asp:ListItem Value='4'>The Funked Out</asp:ListItem>
</asp:DropDownList>
<asp:RequiredFieldValidator ID='validateRoom' runat='server'
ErrorMessage='You must select a room.'
ControlToValidate='roomList' Display='None' />
</td>
</tr>
<tr>
<td valign='top'>
Attendees:</td>
<td valign='top'>
<asp:ListBox ID='attendeeList' runat='server' Width='160px'
SelectionMode='Multiple' Rows='6'>
<asp:ListItem Value='1'>Bill Gates</asp:ListItem>
<asp:ListItem Value='2'>Steve Ballmer</asp:ListItem>
<asp:ListItem Value='3'>Vincent Price</asp:ListItem>
<asp:ListItem Value='4'>Vlad the Impaler</asp:ListItem>
<asp:ListItem Value='5'>Iggy Pop</asp:ListItem>
<asp:ListItem Value='6'>William</asp:ListItem>
</asp:ListBox>
</td>
</tr>
```

Here you are associating ListItem objects with the two web server controls. These objects are not web server controls in their own right (they simply inherit from System.Object), which is why you don't need to use Runat="server" on them. When the page is processed, the <asp:ListItem> entries are used to create ListItem objects, which are added to the Items collection of their parent list control. This makes it easier for you to initialize lists than to write code for this yourself (you would need to create a ListItemCollection object, add ListItem objects, and then pass the collection to the list control). Of course, you can still do all this programmatically if you want.

```
<asp:RequiredFieldValidator ID='validateAttendees' runat='server'
ErrorMessage='You must have at least one attendee.'
ControlToValidate='attendeeList' Display='None' />
</td>
</tr>
<tr>
<td align='center' colspan='3'>
<asp:Button ID='submitButton' runat='server' Width='100%'
Text='Submit meeting room request' />
</td>
</tr>
<tr>
<td align="center" colspan="3">
    <asp:ValidationSummary ID="validationSummary" Runat="server"
        HeaderText="Before submitting your request:" />
    </td>
    </tr>
    </table>
    <div>
    <p>
    Results:
    <asp:Label Runat="server" ID="resultlabel" Text="None." />
    </p>
    </div>
    </form>
    </body>
    </html>
```

In design view, the form you have created looks like Figure 40-7. This is a fully functioning UI, which maintains its own state between server requests, and validates user input. Considering the brevity of the preceding code, this is quite something. In fact, it leaves you with very little to do, at least for this example; you just need to specify the button click event for the submission button.

![](img/70ec1e507fa16a933b9a183760a019c9_1228_0.png)

### FIGURE 40-7

Actually, that's not quite true. So far, you have no validation for the calendar control. All you need to do is give it an initial value. You can do this in the Page_Load() event handler for your page in the code-behind file:

```
protected void Page_Load(object sender, EventArgs e)
{
    if (!this.IsPostBack)
    {
        calendar.SelectedDate = DateTime.Now;
    }
}
```

code snippet PCSWebSite2/Default.aspx.cs

Here you just select today's date as a starting point. Note that you first check to see if Page_Load() is being called as the result of a postback operation, by checking the IsPostBack property of the page. If a postback is in progress, this property will be true and you leave the selected date alone (you don't want to lose the user's selection, after all).

To add the button click handler, simply double-click the button and add the following code:

```
protected void submitButton_Click(object sender, EventArgs e)
{
    if (this.IsValid)
    {
        resultLabel.Text = roomList.SelectedItem.Text +
            " has been booked on " +
            calendar.SelectedDate.ToLongDateString() +
            " by " + NameBox.Text + " for " +
            eventBox.Text + " event. ";
        foreach (ListItem attendee in attendeeList.Items)
        {
            if (attendee.Selected)
            {
                resultLabel.Text += attendee.Text + ", ";
            }
        }
        resultLabel.Text += " and " + NameBox.Text +
            " will be attending.";
    }
}
```

Here you just set the resultLabel control Text property to a result string, which will then appear below the main table. In IE, the result of such a submission might look something like Figure 40-8, unless there are errors, in which case the ValidationSummary will activate instead, as shown in Figure 40-9.

![](img/70ec1e507fa16a933b9a183760a019c9_1229_0.png)

### FIGURE 40-8

![](img/70ec1e507fa16a933b9a183760a019c9_1230_0.png)

### FIGURE 40-9

## ADO.NET AND DATA BINDING

The web site you created in the previous section is perfectly functional, but it contains only static data. In addition, the event-booking process does not include persisting event data. To solve both of these problems, you can make use of ADO.NET to access data stored in a database, so that you can store and retrieve event data along with the lists of rooms and attendees.

Data binding makes the process of retrieving data even easier. Controls such as list boxes (and some of the more specialized controls you’ll look at a bit later) come enabled for this technique. They can be bound to any object that exposes an IEnumerable, ICollection, or IListSource interface, as well as any of the data source web server controls.

In this section, you start by updating your event-booking application to be data-aware, and then move on to take a look at some of the other results you can achieve with data binding, using some of the other data-aware web controls.

### Updating the Event-Booking Application

To keep things separate from the last example, create a new empty web site called PCSWebSite3 in the directory C:\ProCSharp\Chapter40, and copy the code from the PCSWebSite2 application created earlier into the new application. Before you start on your new code, take a look at the database you will be accessing.

### The Database

For the purposes of this example, you will use a Microsoft SQL Server Express database called MeetingRoomBooker.mdf, which is part of the downloadable code for this book. For an enterprise-scale application, it makes more sense to use a full SQL Server database, but the techniques involved are practically identical, and SQL Server Express makes life a bit easier for testing. The code will also be identical.
