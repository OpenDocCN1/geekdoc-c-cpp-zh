NOTE: When the items in two data structures are related by their indexes, it is said that a **parallel relationship** exists between the data structures.

Step 7: Next, you create the form's Load event handler. Switch back to the Designer and double-click any part of the form that does not contain a control. This opens the code editor, and you will see an empty event handler named `Form_Load`. Complete the event handler by typing the code shown in lines 86–90 in Program 8-6. The statement in line 87 calls the `ReadFile` method, and line 90 calls the `DisplayNames` method.

Step 8: Now you create the SelectedIndexChange event handler for the `nameListBox` control. Switch back to the Designer and double-click the `nameListBox` control. This opens the code editor, and you will see an empty event handler named `nameListBox_SelectedIndexChanged`. Complete the event handler by typing the code shown in lines 95–99 in Program 8-6.

We mentioned in Step 6 that the names in the ListBox and the objects in `phoneList` are related by their indexes. When the user selects a name from the ListBox, all we have to do is get that item's index and then use that same index to retrieve the corresponding object from `phoneList`. That is exactly what happens in this event handler. Line 96 gets the index of the selected item in the `nameListBox` control and assigns it to the `index` variable. Line 99 uses the `index` variable to get an object from `phoneList`. The retrieved object's phone field is assigned to `phoneLabel.Text`.

Step 9: Switch your view back to the Designer and double-click the `exitButton` control. In the code editor you will see an empty event handler named `exitButton_Click`. Complete the event handler by typing the code shown in lines 104–105 in Program 8-6.

Step 10: Save the project. Then, press [key icon] on the keyboard or click the Start Debugging button ([play icon]) on the toolbar to compile and run the application. When the application runs, select various names in the ListBox to confirm that the application works properly. When you are finished, click the Exit button to exit the application.

# Program 8-6 Completed code for Form1 in the Phonebook application

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 using System.IO;
12
13 namespace Phonebook
14 {
15     struct PhoneBookEntry
16     {
17         public string name;
18         public string phone;
19     }
```