![](bbox=[0.038, 0.078, 0.922, 0.525])

# Figure : 4.15 Starting the webservice and creating the proxy for your solution.

We need to make a client who will absorb this “Maths Webservice”. Add “WebserviceClient.aspx” and create a UI as shown below. In the button click put in the following code. “LocalHost.ClsMaths” is the proxy object by which you can make calls to the webservice.

```
Sub cmdCalculate_Click(ByVal sender As Object, ByVal e As System.EventArgs)
    Dim pobjMaths As New localhost.ClsMaths
    lblResult.Display.Text = Convert.ToString (pobjMaths.AddTwoNumbers (Convert.ToInt16(txtNumber1.Text), Convert.ToInt16(txtNumber2.Text)))
End Sub
```