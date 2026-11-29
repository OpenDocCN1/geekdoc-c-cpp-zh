![](bbox=[0.246, 0.088, 0.679, 0.292])

# Figure 16-1: The ATL MMC SnapIn Wizard helps you configure your MMC snap-in.

+   10. Type CompName in the Short Name field. The ATL Object Wizard will automatically add appropriate entries to the rest of the fields.

+   11. Click the MMC tab. You'll see a dialog like the one shown in Figure 16-2. This is where you'll define additional features for the MMC snap-in. Like most COM objects, an MMC snap-in depends on interfaces to define its functionality. In this case, there are special interfaces you can implement to augment the basic snap-in functionality. Notice that you can also make a snap-in to an extension of an existing node (another snap-in). A snap-in will default to providing persistent storage and an About dialog. In this case, we have no need for persistent storage since the result we'll create is immediate.

![](bbox=[0.246, 0.503, 0.679, 0.706])

# Figure 16-2: The MMC tab allows you to configure MMC specific settings.

+   12. Clear Supports Persistence. This will slightly reduce the complexity of creating the snap-in.

+   13. Click Finish. Visual C++ will create the snap-in.

# Adding Some Code

This example shows you how to create a simple single-node MMC snap-in that displays GetComputerNameEx() outputs. As a result, we won't be doing anything with the MMC Scope Pane.