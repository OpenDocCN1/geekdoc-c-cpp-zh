```
Dim web = SPContext.Current.Web
Dim list = web.Lists.TryGetList("Contacts")
If list IsNot Nothing Then
    Dim item = list.Items.Add()
    item("Title") = CInt(Me.DropDownList1.SelectedValue)
    Dim item = list.Items.GetItemById(id)
    LastNameTextBox.Text = item("Title").ToString()
    FirstNameTextBox.Text = item("First Name").ToString()
    CompanyTextBox.Text = item("Company").ToString()
    BusinessPhoneTextBox.Text = item("Business Phone").ToString()
End If
End Sub
End Class
```

Code snippet from VisualWebPart1UserControl.ascx.vb

The last thing to do before testing out the Web Part is to set the name and description that will be shown to the user in the Web Part Gallery. Double-click VisualWebPart1.webpart in the Solution Explorer and update the two property elements as shown here:

<properties>
<property name="Title" type="string">Contacts Editor Part</property>
<property name="Description" type="string">**This is a test**</property>
</properties>

Oh, it appears there is one more last thing to do before testing your Web Part. Make sure you have a Contacts list with same data in it. If you don't, then install and activate one of the Simple Features created in the Features section. The easy way to do this is to open the SimpleFeatureVisualStudio solution, right-click on the project in the Solution Explorer, and select Deploy. This will deploy the solution and activate the Feature contained within.

Press F5 to deploy your Web Part and bring up the test site in the browser. You'll be directed to a page that will let you create a page with which you can test your work. Name the page TestPage.aspx, choose the Full Page, Vertical Layout Template, and scroll down to find and click the Create button (see Figure 24-27).

![](bbox=[0.15, 0.57, 0.77, 0.94])

FIGURE 24-27