In the sample application, Step02-Events.aspx is the completed version of the page up to the end of this section.

Add an event handler for the Click event of the Submit button. In the event handler show the values for the name and e-mail entered by the user in the Result label. The code shown here will accomplish this:

```
Protected Sub SubmitButton_Click(ByVal sender As Object, ByVal e As EventArgs)
    Handles SubmitButton.Click
    ResultsLabel.Text = String.Format("You entered Name: {0} and Email: {1}",
        NameTextBox.Text, EmailTextBox.Text)
End Sub
```

Figure 21-8 shows the page before the Submit button is clicked and Figure 21-9 shows the page after.

![](bbox=[0.146, 0.306, 0.746, 0.523])

FIGURE 21-8

![](bbox=[0.146, 0.563, 0.746, 0.783])

FIGURE 21-9

# Page Life Cycle

In addition to handling the events of controls, you will often want to handle the events raised during the life cycle of the page. This enables you to tailor the generation of the page to suit your needs.