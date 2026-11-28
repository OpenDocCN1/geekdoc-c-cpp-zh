
the objects that each element will reference. This can be done one element at a time, as shown here:

```
phones[0] = new CellPhone();
phones[1] = new CellPhone();
phones[2] = new CellPhone();
phones[3] = new CellPhone();
```

Or, it can be done with a loop, as shown here:

```
for (int index = 0; index < phones.Length; index++)
{
   phones[index] = new CellPhone();
}
```

Alternatively, you can initialize the array elements in the declaration statement:

```
CellPhone[] phones = {
   new CellPhone(), new CellPhone(),
   new CellPhone(), new CellPhone()
};
```

The following shows another example. This code creates a BankAccount array and initializes its elements with references to four BankAccount objects.

```
BankAccount[] accounts = {
   new BankAccount(1000),
   new BankAccount(2000),
   new BankAccount(3000),
   new BankAccount(4000)
};
```

Notice the arguments that are passed to the BankAccount constructor for each object. If the following code were executed, it would display “The balance is 1000”, “The balance is 2000”, and so forth:

```
for (int index = 0; index < accounts.Length; index++)
{
   MessageBox.Show("The balance is " +
   accounts[index].Balance);
}
```

The following code performs the same operation using a foreach loop:

```
foreach (BankAccount acct in accounts)
{
   MessageBox.Show("The balance is " +
   acct.Balance);
}
```

## Lists of Class Type Objects

In Chapter 7, we discussed the List class, which is a container for storing a collection of objects. Here is an example of how you would create a List that can hold CellPhone objects:

```
List<CellPhone> phoneList = new List<CellPhone>();
```

This statement creates a List object, referenced by the phoneList variable. Notice that the word CellPhone is written inside angled brackets, <>, immediately after the word List. This specifies that the List can hold only objects of the CellPhone class type.

To add an object to a List, you use the Add method. The following code shows an example:

```
1 // Create a List to hold CellPhone objects.
2 List<CellPhone> phoneList = new List<CellPhone>();
3 // Create an instance of the CellPhone class.
4 CellPhone myPhone = new CellPhone();
5
6 // Assign values to the object's properties.
7 myPhone.Brand = "Acme Electronics";
8 myPhone.Model = "M1000";
9 myPhone.Price = 199;
10
11 // Add the object to the List.
12 phoneList.Add(myPhone);
13
```

The statement in line 2 creates a List named phoneList that can hold CellPhone objects. Line 5 creates an instance of the CellPhone class, referenced by the myPhone variable. Lines 8–10 assign values to the object's properties. Line 13 adds the object to the List.

In Tutorial 9-4, you complete an application that uses a List to hold a collection of CellPhone objects.

### Tutorial 9-4: Completing the Cell Phone Inventory Application

VideoNote Tutorial 9-4: Completing the Cell Phone Inventory Application

In this tutorial, you complete the Cell Phone Inventory application. Figure 9-16 shows the application's form, which has already been created for you. When you run the completed application, you can enter data about a cell phone into the TextBox controls. When you click the Add Phone button, that data is assigned to a CellPhone object's properties and then the object is added to a List. You can do this as many times as you wish. Each time you add a cell phone, its brand and model is displayed in the list box. If you select a phone in the list box, the application displays that phone's price.

**Figure 9-16** The Cell Phone Inventory application's form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_591_0.png)

Figure 9-17 shows an example of the application at run time. In the figure, five cell phones have been added, and Atlantic Mobile S2 has been selected in the list box. The selected phone's price is displayed in the message box.

- **Step 1:** Start Visual Studio. Open the project named Cell Phone Inventory in the Chap09 folder of the Student Sample Programs. Notice that the CellPhone class has already been added to the project for you in the file CellPhone.cs.

**Figure 9-17** The Cell Phone Inventory application running

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_592_0.png)

- **Step 2:** Open the Form1.cs file in the code editor. Write the comment and the declaration for phoneList, which appears in lines 15 and 16 in Program 9-7. Notice that phoneList is declared as a field in the Form1 class. It will be available to all the methods in the class.

- **Step 3:** Type the comments and code for the GetPhoneData method, shown in lines 23–47 of Program 9-7. Notice that the method accepts a CellPhone object as an argument. The purpose of the GetPhoneData method is to read the data that the user has entered into the form’s text boxes and store that data in the argument object’s properties. (This method might look familiar. We used it in Tutorial 9-2.)

- **Step 4:** Switch your view to the Form1 form in the Designer and double-click the addPhoneButton control. This opens the code editor, and you will see an empty event handler named addPhoneButton_Click. Complete the event handler by typing the code shown in lines 51–70 in Program 9-7. Let’s look at the code: Line 52: This statement creates a CellPhone object in memory, referenced by a variable named myPhone. Line 55: This statement calls the GetPhoneData method, passing the myPhone object as an argument. After the method executes, the myPhone object’s properties are set to the data entered by the user. Line 58: This statement adds the myPhone object to the phoneList. Lines 61–62: These statements add an entry to the phoneListBox control displaying the myPhone object’s Brand and Model properties. Lines 65–67: These statements clear the contents of the TextBox controls. Line 70: This statement sets the focus to the brandTextBox control. Note that each CellPhone object that is added to the phoneList has a corresponding item in the ListBox control. An object in the phoneList and its corresponding item in the ListBox share the same index. For example:
  - The CellPhone object at index 0 in phoneList corresponds to the item at index 0 in the ListBox.
  - The CellPhone object at index 1 in phoneList corresponds to the item at index 1 in the ListBox.
  Recall from Chapter 8 that when the items in two data structures are related by their indexes, it is said that a parallel relationship exists between the data structures.

- **Step 5:** Next, you create the SelectedIndexChanged event handler for the phoneListBox control. Switch back to the Designer and double-click the phoneListBox control. This opens the code editor, and you will see an empty event handler named phoneListBox_SelectedIndexChanged. Complete the event handler by typing the code shown in lines 75–79 in Program 9-7. We mentioned in Step 4 that the items in the list box and the objects in the phoneList are related by their indexes. When the user selects an item from the list box, all we have to do is get that item’s index and then use that same index to retrieve the corresponding object from the phoneList. That is exactly what happens in this event handler. Line 76 gets the index of the selected item in the phoneListBox control and assigns it to the Index variable. Line 79 uses the Index variable to get an object from phoneList and display its Price property in a message box.

- **Step 6:** Switch your view back to the Designer and double-click the exitButton control. In the code editor you will see an empty event handler named exitButton_Click. Complete the event handler by typing the code shown in lines 84 and 85 in Program 9-7.

- **Step 7:** Save the project. Then, press on the keyboard or click the Start Debugging button on the toolbar to compile and run the application. When the application runs, enter some sample data in the TextBox controls and click the Add Phone button. Repeat this with several different sets of data. Each time you add a phone, you should see its brand and model displayed in the list box. After you have entered data for several phones, click the entries that appear in the list box to see each phone’s price. Click the Exit button when you are finished.

### Program 9-7 Completed code for Form1 in the Cell Phone Inventory application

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
11 namespace Cell_Phone_Inventory
12 {
13 public partial class Form1 : Form
14 {
15 // List to hold CellPhone objects
16 List<CellPhone> phoneList = new List<CellPhone>();
17
18 public Form1()
19 {
20 InitializeComponent();
21 }
22
23 // The GetPhoneData method accepts a CellPhone object
24 // as an argument. It assigns the data entered by the
25 // user to the object’s properties.
26 private void GetPhoneData(CellPhone phone)
27 {
28 // Temporary variable to hold the price.
29 decimal price;
```
