# Figure 8-14 The contents of the PhoneList.txt file

![](bbox=[0.39, 0.13, 0.65, 0.28])

line that is read from the file will be tokenized, using the comma character as a delimiter. This will result in two string tokens: one containing a person's name and the other containing a phone number. The tokens are stored in an instance of the following PhoneBookEntry structure:

```
struct PhoneBookEntry
{
    public string name;
    public string phone;
}
```

The PhoneBookEntry object is then added to a List. When the ReadFile method is finished, the List will contain a PhoneBookEntry object for each line in the PhoneList.txt file.

The Load event handler then calls another method named DisplayNames. The DisplayNames method steps through the List, getting the name field of each object and adding the name to the ListBox control. When the DisplayNames method is finished, the ListBox control will display all the names that are contained in the List.

When the user clicks a name in the ListBox control, a SelectedIndexChanged event occurs. You are to write an event handler that responds to this event. The event handler gets the index of the selected item in the ListBox control, and it uses that index to retrieve an object from the List. The object contains the phone number for the selected name, which is displayed in a Label control.

+   1. **Step 1:** Start Visual Studio. Open the project named Phonebook in the Chap08 folder of the Student Sample Programs.
+   2. **Step 2:** Open the Form1 form's code in the code editor. Type the using System.IO; directive shown in line 10 of Program 8-6. This directive is necessary because we will create a StreamReader object to read input from a file.
+   3. **Step 3:** Write the declaration of the PhoneBookEntry structure, shown in lines 14–18. Make sure you write the declaration inside the PhoneBook namespace, exactly as shown in Program 8-6.
+   4. **Step 4:** Next you write the comment and the declaration for phoneList, which appears in lines 22–24 in Program 8-6. Notice that phoneList is declared as a field in the Form1 class. It is available to all the methods in the class.
+   5. **Step 5:** Write the comments and code for the ReadFile method, shown in lines 31–72 of Program 8-6. The ReadFile method opens the PhoneList.txt file. The while loop that begins in line 51 iterates until the end of the file is reached. In each iteration of the loop, the following lines of code are executed: