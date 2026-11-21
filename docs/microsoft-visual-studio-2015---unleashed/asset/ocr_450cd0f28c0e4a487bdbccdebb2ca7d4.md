![](bbox=[0.126, 0.073, 0.875, 0.467])

# FIGURE 22.13 Associating the form region with a message class.

When finished, Visual Studio generates the code to match the form region properties provided in the wizard. You are now ready to construct the UI for your region.

The visual designer for an Outlook form region looks identical to the Windows Forms Designer: It is essentially a blank canvas onto which you drag controls. So at this point, the typical Windows Forms development process kicks in, enabling you to create the behavior and the look and feel as you need.

No other code is necessary for Outlook to display the form region when the associated message class is invoked. For this example, because we selected the mail message class earlier when we executed the Form Region Wizard, the region automatically shows up anytime we create a new email item (as shown in Figure 22.14).