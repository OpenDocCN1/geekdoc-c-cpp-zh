```
TextBox1.Text &= "Is Authenticated: " & objIdentity.IsAuthenticated.ToString()
Dim objWindowsPrincipal As New WindowsPrincipal(objIdentity)
' Detects whether the user is part of an authorized group.
TextBox1.Text &= "Is In Role Users? " & objPrincipal.IsInRole("Users")
& Environment.NewLine
TextBox1.Text &= "Is In Role Administrators? "
& objPrincipal.IsInRole("Administrators")
End Sub
```

Code snippet from Form1.vb

This code illustrates a few of the properties that could be used to validate against when a caller wants to run your code. The attribute at the top of this is commented out at this point by design. It represents a declarative security check similar to what you would use from the XAML in a WPF or Silverlight project. First, however, lets examine this code being run, as shown in Figure 32-1.

![](bbox=[0.55, 0.26, 0.88, 0.49])

FIGURE 32-1

It starts by retrieving the user name of the currently authenticated Windows principal. Pay attention to the fact that this is a fully qualified username with the machine name included. It then uses the identity checks to see if the current identity is the Guest account, and ensures that the user was authenticated.

At this point the snippet creates a new WindowsPrincipal based on the current user's identity. This object allows you to query to see if the current user is in a role. In this case, my account is in the role of a user as a member of the Users security group, but is not in the role of an administrator even though it is part of the Administrators group.

Roles are typically defined via security groups, but I was careful to not say that this method allowed you to determine if a user were in a given group. That's because under Windows Vista and Windows 7, the operating system keeps a user from running in the Administrator role even if they are part of the Administrators group. Thus, the check for whether the code is running in the role Administrators returns false — even though my WSheldon account is in fact a member of the Administrators group on this machine. Only if the user chooses to have their permission elevated will this query return true.

> > The issue of permission elevation in relation to User Access Control (UAC) and the fact that the WSheldon account is in fact an Administrator on the system is discussed later in this chapter.

However, now uncomment the attribute line that precedes this method. Notice that it is making a Demand security query and passing a user name, and a role name as part of this name. Because these are named optional parameters, the code could in theory only check for a role, which is a much more usable check in a real-world application. However, in this case only use a name and do not include the machine as part of the full user name. As a result, when ButtonTest is clicked this declarative check fails and the error shown in Figure 32-2 is displayed.