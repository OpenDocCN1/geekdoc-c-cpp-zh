![](bbox=[0.265, 0.085, 0.735, 0.47])

FIGURE 2.5 Block Library Dialog window showing check boxes for all model block types.

+   7. Specify the control tab order: choose Layout/Tab Order and click the numbers in the desired order and then choose Layout/Tab Order to return to the layout editor.
+   8. Check mnemonics: right-click on the dialog window and click check mnemonics (leave duplicates if they represent the same dialog control).

The Block Library Dialog window is shown with all group boxes and their relevant check boxes. Two check boxes are repeated: i.e., Subsystem Out (Sink Blocks) and Subsystem In (Source Blocks). The primary versions of these are found in the Subsystem Blocks group box. However, the IDs for the repeated check boxes will link to the same event-handler function if enabled. These check boxes may be disabled altogether, as shown, in which case they would serve as an implicit comment to the user that they may be considered as Sink/Source blocks, but are found in the Subsystem Blocks group box.

# 2.6.2 ATTACH A CLASS TO THE DIALOG WINDOW

Now that the dialog resource exists, a class is to be attached to it such that the user selections made through the dialog may be interpreted and used to ultimately add blocks to the diagram model. The actual dialog object will be declared in the OnEditAddMultipleBlocks() function of the CDiagramEngDoc class given in the following. Attach the class to the dialog as follows:

+   1. Select the IDD_BLOCKLIBDLG resource from the ResourceView tab on the Workspace pane, to show the corresponding dialog window in the editor area (Figure 2.5), and right-click on the dialog to invoke the Class Wizard.
+   2. A message box appears with the content: "IDD_BLOCKLIBDLG is a new resource. Since it is a dialog resource you probably want to create a new class for it. You can also select an existing class." The option (1) to create a new class or (2) to select and existing class is provided. Create a new class with the name CBlockLibDlg and base class CDialog.