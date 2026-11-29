Just to make it easier for you to compare the creation process for ATL and MFC components, we'll follow approximately the same sequence of construction steps; it's just that the way you need to perform the steps will be different. The following sections will show you how to create a duplicate of the On/Off pushbutton control that we've just created using MFC.

Note The ATL version of the control uses approximately the same resources as the MFC version of the control. However, implementing the resources requires more code than an MFC control because nothing is automatic in an ATL control. For example, you have to write all of the code required to display an About box. See the source code found in the IChapter 06\PButton1 folder of the source code CD for details.

# Creating the ATL Version Program Shell

As with the MFC example, the first thing we need to do is create a program shell for our ActiveX control. However, in this case, we'll need to perform additional preparatory work, because ATL doesn't assume anything at all about the control you want to create. For example, the program shell won't include any objects, which means that you'll need to add everything manually. The following sections will show you how to create an ATL program shell that approximates the MFC shell we created in the previous section.

# Creating an ATL Program Shell

The first task is to create an ATL program shell. Begin by creating a new ATL Project using the options in the New Project dialog box. The example uses a name of PButton2. The following procedure shows how to complete the shell.

+   1. Select the Application Settings tab of the ATL Project Wizard. We'll need to use the DLL format for this control—even though an ActiveX control normally uses an ActiveX control extension, it's really a DLL. In addition, we'll want to combine the proxy and stub code so that the resulting file consumes just one DLL instead of two.
+   2. Clear the Attributed option. (We'll discuss attributed programming techniques in Chapter 13.)
+   3. Check the Allow merging of proxy/stub code option. Choosing this option will allow Visual C++ to create a single control file.
+   4. Click Finish. Visual C++ will create the empty ATL project shell for you.

# Adding an Object to the Program Shell

All of the extra work you have to do to create an ATL shell pays off in one respect: design flexibility. When you create an ActiveX component shell using MFC, there's a single field on one of the wizard dialogs that allows you to choose how many objects the component will contain. If you change your mind later on, you have to go through a lot of extra work to add another object—and forget about removing an object without a lot of hair pulling. ATL makes life easier by allowing you to add objects when you decide that you need them. Removing an object may be a little harder, but it's not nearly as difficult as when you use MFC. The following procedure shows you how to add an ATL ActiveX object to the program shell we created in the previous section.

+   1. Right-click the PButton2 folder on the Class View tab, then choose Add | Add Class from the context menu. You'll see the Add Class dialog.
+   2. Highlight the ATL Control icon, then click Open. You'll see the ATL Control Wizard. The Names tab is where you assign a name to your control. This tab also contains the names of the files used to support the control.
+   3. Type PButton2Ctl in the Short Name field. Visual C++ will automatically add default entries to the remaining fields for you. However, the name in the Type field isn't very descriptive, and that's what will get displayed in the various control selection dialogs.
+   4. Type On/Off Pushbutton Control (ATL) in the Type field. Changing this entry will make it easier for someone to find the control in a list and reduce the chance that someone will choose it by mistake.