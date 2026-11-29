![](bbox=[0.273, 0.086, 0.664, 0.348])

+   7. Highlight Sngl_Doc.EXE. Click OK. Change the Name property for this entry to Single Document Example.

+   8. Right-click in the right pane. Choose Create Shortcut from the context menu. You'll see a Shortcut Properties dialog. Highlight Sngl_Doc.HLP. Click OK. Change the Name property for this entry to Single Document Help. Now we need a user interface.

+   9. Double-click User Interface in Project Explorer. You'll see a list of interface dialogs like the one shown here. The display shows the dialogs the user will see in the order the user will see them. One way to look at this dialog is as a script of the installation process. Unlike with InstallShield, you don't see what the actual dialog looks like until you create the application. Customization options normally include elements like the background image. I won't add a background image to the sample, but you could use something like the corporate logo for an installation program for this environment. We'll want to make this installation look similar to the one we created in InstallShield, so you'll need to add a new dialog.

![](bbox=[0.273, 0.592, 0.492, 0.842])

+   10. Right-click Start and choose Add Dialog from the context menu. You'll see an Add Dialog dialog. Highlight Customer Information and click OK. Visual Studio Installer will add the new dialog to the installation application. Since this is a corporate application,