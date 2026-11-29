```
private void cmdCancel_Click(object sender, EventArgs e)
{
    accConnection.Close();
    accConnection.Dispose();
    Application.Exit();
}
```

# Figure 5.75 Coding for the Cancel button Click method.

```
public LogInForm getLogInForm()
{
    return this;
}
```

# Figure 5.76 Coding for the getLogInForm method.

Before we can finish the coding for this part, we need to do two more coding jobs: the first one is for our last button, Cancel. The purpose for this coding is to clean up the objects used in this form. Return to the LogIn form window by clicking the View Designer button from the Solution Explorer window, and then double-click on the Cancel button to open its Click method. Enter the codes shown in Figure 5.75 into this method.

To release the Connection object, a Close() method is called first. Then the Dispose() method is used to finish this release. Finally the system method Application.Exit() is called to close the whole project. Please note that the Connection instance would not be released if this Cancel button were not clicked. In the normal case, we still need to use this Connection object for the following data query if the login process is successful.

The second coding is to reserve a reference of the current form LogInForm. The purpose to keep this reference is that we can access this LogInForm object later from other objects or classes when we need to use it, for example, we need to access it from the SelectionForm object to close this form window as the Exit button is clicked by the user. Add the codes shown in Figure 5.76 to the end of the code window of the LogInForm.

It is the time for us to test our project. Click the Start button to begin our project. Enter ybai and rebak as the username and the password into the two textboxes on the LogIn form window, as shown in Figure 5.77a; then click on the TabLogIn button. A successful message is displayed and it means that our data query is successful, which is shown in Figure 5.77b.

Click on OK to the MessageBox dialog, and then click on the ReadLogIn button to test our data query by using the DataReader method. Similarly, a successful message is displayed. You can try to enter other correct usernames and passwords to test the project, and even to enter some wrong usernames or passwords to see what will happen. Click on the Cancel button to terminate the project.

Our project is successful! But before we can move on, do not forget to comment out two successful MessageBoxes in the two Click methods we just developed.