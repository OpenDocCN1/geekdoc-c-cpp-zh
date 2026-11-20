menu items. This sort of message handler is specifically aimed at updating the menu item properties before the item is displayed.

Go back to viewing the IDR_SketchTYPE menu in the editor window. Right-click the Black item in the Color menu and select Add Event Handler from the pop-up menu. You can then select CSketcherDoc as the class and UPDATE_COMMAND_UI as the message type, as shown in Figure 15-10.

![](bbox=[0.15, 0.23, 0.65, 0.55])

# FIGURE 15-10

The name for the update function has been generated as OnUpdateColorBlack(). Because this seems a reasonable name for the function you want, click the Add and Edit button and have the Event Handler Wizard generate it. As well as the skeleton function definition in CSketcherDoc.cpp being generated, its declaration is added to the class definition. An entry for it is also made in the message map in the CSketcherDoc.cpp that looks like this:

```
ON_UPDATE_COMMAND_UI(ID_COLOR_BLACK, &CSketcherDoc::OnUpdateColorBlack)
```

This uses the ON_UPDATE_COMMAND_UI() macro that identifies the function you have just generated as the handler to deal with update messages corresponding to the ID shown. You could now enter the code for the new handler, but I'll let you add command update handlers for each of the menu items for both the Color and Element menus first.

# Coding a Command Update Handler

You can access the code for the OnUpdateColorBlack() handler in the CSketcherDoc class by selecting the function in Class View. This is the skeleton code for the function:

```
void CSketcherDoc::OnUpdateColorBlack(CCmdUI* pCmdUI)
{

```