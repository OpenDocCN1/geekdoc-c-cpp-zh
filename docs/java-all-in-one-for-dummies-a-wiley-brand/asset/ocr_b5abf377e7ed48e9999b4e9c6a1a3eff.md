objects that includes each item selected by the user. When you retrieve these objects, you have to cast each one to the appropriate type; Java doesn't provide any way to cast the entire array.

You can call the following method from an action listener for the list box shown in Figure 4-2 earlier in this chapter:

```
public void buttonOKClicked()
{
   String s = (String)combo1.getSelectedItem();
   JOptionPane.showMessageDialog(combo1,
      "You picked " + s,
      "Your Favorite",
      JOptionPane.INFORMATION_MESSAGE );
}
```

Here the getSelectedItem method retrieves the selected item, casts it to a String, and saves it in a String variable named s. Then a JOptionPane message box is shown to display the user's selection.

If you prefer, you can get the index of the selected item by calling the getSelectedIndex method. You might use this method if the combo box contains string values that correspond to objects stored in an array or a collection. Then you can use the retrieved index value to get the actual object from the collection, as in this example:

```
public void buttonOKClicked()
{
   Object[] toppings = list1.getSelectedValues();
   String msg =
      "You selected the following toppings:\n";
   for (Object topping : toppings)
      msg += (String)topping + "\n";
   JOptionPane.showMessageDialog(list1,
      msg,
      "Your Pizza",
      JOptionPane.INFORMATION_MESSAGE );
   list1.clearSelection();
}
```

Here the getSelectedValues method returns an array that contains the toppings selected by the user. Next, an enhanced for loop is used to build a string that lists each selected topping on a separate line. Then the JOptionPane class is used to display the msg string in a message box.

# Changing list items

By default, the items in a JList component can't be changed after you create the list. If you want to create a list whose items can be changed, you must use another class — DefaultListModel — to create an object called a list model that contains the items you want to display in the JList