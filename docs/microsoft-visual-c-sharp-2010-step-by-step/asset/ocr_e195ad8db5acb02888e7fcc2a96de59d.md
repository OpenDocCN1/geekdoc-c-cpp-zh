Notice that MenuItem elements appear as child items of the Menu control. You can create menu items by typing the code directly into the XAML pane rather than by using the Collection Editor dialog box if you prefer.

+   10. On the Debug menu, click Start Without Debugging to build and run the application.

When the form appears, you should see the menu at the top of the window underneath the title bar. Press the Alt key; the menu should get the focus, and the “F” in “File” and the “H” in “Help” should both be underscored, like this:

![](bbox=[0.22, 0.245, 0.75, 0.28])

If you click either menu item, nothing currently happens because you have not defined the child menus that each of these items will contain.

+   11. Close the form, and return to Visual Studio 2010.

+   12. In the XAML pane, modify the definition of the _File menu item, remove the “/” character from the end of the tag, and add the child menu items together with a closing </MenuItem> element as shown here in bold type:

```
<MenuItem Header="_File" >
    <MenuItem Header="_New Member" Name="newMember" />
    <MenuItem Header="_Save Member Details" Name="saveMember" />
    <Separator/>
    <MenuItem Header="E_xit" Name="exit" />
</MenuItem>
```

This XAML code adds New Member, Save Member Details, and Exit as commands to the File menu. The <Separator/> element appears as a bar when the menu is displayed and is conventionally used to group related menu items. Apart from the separator, each menu item is also given a name because you will need to refer to them later in your application.

> Tip You can also add child menu items to a MenuItem element by using the Collection Editor: Items dialog box. Like the Menu control, each MenuItem element has a property called Items, which is a collection of MenuItem elements. You can click the ellipses button that appears in the Items property in the Properties pane for a MenuItem element to open another instance of the Collection Editor: Items dialog box. Any items that you add appear as child items of the MenuItem element.

+   13. Modify the definition of the _Help menu item, and add the child menu item shown next in bold type:

```
<MenuItem Header="_Help" >
    <MenuItem Header="_About Middleshire Bell Ringers" Name="about" />
</MenuItem>
```