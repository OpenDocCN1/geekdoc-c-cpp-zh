![](bbox=[0.112, 0.086, 0.882, 0.5])

# FIGURE 14-27

Rename the control to `UserLoginControl`, and add a grid, two text blocks, and two TextBoxes (actually, one TextBox and one PasswordBox) to it, as demonstrated in Figure 14-28.

![](bbox=[0.28, 0.625, 0.71, 0.72])

# FIGURE 14-28

In the code-behind add some simple properties to expose the contents of the TextBoxes publicly (getters and setters):

# **VB**

```
Public Property UserName As String
    Get
        Return txtUserName.Text
```