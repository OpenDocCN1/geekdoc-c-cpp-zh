```
mnurecord->MenuItems->AddRange(RecordMenuItems);
mnurecord->Text = "&Record";
mnurecord_First->Index = 0;
mnurecord_First->Text = "&First";
mnurecord_First->AddClick (
    new EventHandler(this, RecordFirst_Click));
mnurecord_Previous->Index = 1;
mnurecord_Previous->Text = "&Previous";
mnurecord_Previous->AddClick (
    new EventHandler(this, RecordPrevious_Click));
mnurecord_Next->Index = 2;
mnurecord_Next->Text = "&Next";
mnurecord_Next->AddClick (
    new EventHandler(this, RecordNext_Click));
mnurecord_Last->Index = 3;
mnurecord_Last->Text = "&Last";
mnurecord_Last->AddClick (
    new EventHandler(this, RecordLast_Click));
```

As you can see, all of the standard entries require an Index and a Text property value. The only exception is the generalized menuSeparator entry, which contains only a Text property value of "-". In addition, you must assign an event handler to the menu entry or it won't do anything. Notice that mnulFile_Print also uses a Shortcut property value. This value enables the user to access the menu command using a keyboard shortcut. Even though the text for mnulFile_Print doesn't include the shortcut key entry, it will appear in the menu, as shown next:

![](bbox=[0.22, 0.64, 0.38, 0.72])

Once you create the individual menu entries, you need to add them to the host menu. Of course, the top menu in the hierarchy is the main menu. You add the submenus to the host menu by creating a Menultem array that contains each of the submenus in the order you want them to appear in the resulting menu. The index property of each menu should theoretically order the menus, but .NET doesn't order them in some situations. In addition, the generalized menuSeparator entry lacks an index, so you'll want to ensure that the order is correct so the separators appear in the right places. One way around the separator problem is to create a unique separator each time one is needed and assign it an Index value. Add the Menultem array to the host menu by calling the **Menultems->AddRange()** method.