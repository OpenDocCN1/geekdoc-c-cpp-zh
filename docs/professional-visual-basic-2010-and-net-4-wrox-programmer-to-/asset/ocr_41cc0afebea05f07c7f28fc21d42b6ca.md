```
.prof.SetPropertyValue("FirstName", TextBox1.Text)
'prof.SetPropertyValue("LastName", TextBox2.Text)

Web Site projects
Profile.FirstName = TextBox1.Text
Profile.LastName = TextBox2.Text
PopulateLabel()
End Sub

Private Sub PopulateLabel()
    ' Web Application projects
    'Dim prof = HttpContext.Current.Profile
    'Label1.Text = "First name: " & prof.GetPropertyValue("FirstName") & _
    '    " Last name: " & prof.GetPropertyValue("LastName")

    ' Web Site projects
    Label1.Text = "First name: " & Profile.FirstName & _
        " Last name: " & Profile.LastName
End Sub
</script>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title>Welcome</title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:LoginName ID="LoginName1" runat="server" />
        <br />
        <br />
        First name:<br />
        <asp:TextBox ID="TextBox1" runat="server"></asp:TextBox>
        <br />
        Last name:<br />
        <asp:TextBox ID="TextBox2" runat="server"></asp:TextBox>
        <br />
        <asp:Button ID="Button1" runat="server" Text="Submit Information"
            OnClick="Button1_Click" />
        <br />
        <br />
        <asp:Label ID="Label1" runat="server"></asp:Label>
    </div>
    </form>
</body>
</html>
```

When this page is posted back to itself, the values entered into the two text boxes are placed into the personalization engine and associated with this particular user through the Profile object. Once stored in the personalization engine, they are then available to you on any page within the application through the use of the same Profile object.

# MICROSOFT AJAX (ASP.NET AJAX)

In Web development, AJAX (asynchronous JavaScript and XML) is a term that signifies the capability to build rich, interactive applications. These applications contain client-side code that responds to user interactions by making asynchronous Web service calls via the XMLHttpRequest object and then updating areas of the page using the Document Object Model (DOM). Because the Web service calls are made asynchronously, the page remains responsive to the user throughout the process.