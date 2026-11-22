```
public static void main (String args [])
{
   CheckRadioDemo c = new CheckRadioDemo ();
   c.setTitle ("Adding Radio button and check box");
   c.setSize (300,300);
   c.setVisible (true);
}
```

In Listing 9, you create a class named CheckRadioDemo, which extends the Frame class to use the methods of this class. Inside the CheckRadioDemo class, you first create objects of the Label, CheckboxGroup, and Checkbox classes and then create the constructor of the CheckRadioDemo class.

Inside the constructor, memory is allocated to the objects and the CheckboxGroup object is passed to the c1 and c2 Checkbox objects to create radio buttons. The objects are then added to the frame window by using the add() method. Figure 9 shows the output of Listing 9:

![](bbox=[0.38, 0.39, 0.68, 0.56])

**Figure 9: Displaying Radio Buttons and Check Boxes in a Frame Window**

Figure 9 shows a group of radio button and check boxes in a frame window.

+   Handling a Choice List

The Choice class helps you to create a drop-down list. This class has only one constructor, Choice(), which is used to create an empty choice list. Table 15 lists noteworthy methods of the Choice class:

| Method | Description |
| :--- | :--- |
| void add(String item) | Adds an item to a choice component. |
| void addItemListener(ActionListener al) | Adds the specified item listener to receive events from a choice component. |
| void removeItemListener(ActionListener al) | Removes the item listener from a choice component so that it no longer receives item events. |