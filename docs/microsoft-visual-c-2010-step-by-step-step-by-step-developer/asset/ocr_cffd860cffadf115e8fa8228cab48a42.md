> **Note** Remember that you can also use Solution Explorer to access the code; click the plus sign, +, to the left of the MainWindow.xaml file, and then double-click MainWindow.xaml.cs.

+   3. In the Code and Text Editor window, find the showFloatValue method.

> **Tip** To locate an item in your project, on the Edit menu, point to Find and Replace, and then click Quick Find. A dialog box opens, asking what you want to search for. Type the name of the item you’re looking for, and then click Find Next. By default, the search is not case sensitive. If you want to perform a case-sensitive search, click the plus button, +, next to the Find Options label to display additional options, and select the Match Case check box. If you have time, you can experiment with the other options as well. You can also press Ctrl+F (press the Control key, and then press F) to display the Quick Find dialog box rather than using the Edit menu. Similarly, you can press Ctrl+H to display the Quick Replace dialog box. As an alternative to using the Quick Find functionality, you also locate the methods in a class by using the classes drop-down list box above the Code and Text Editor window, on the right. The class members drop-down list box displays all the methods in the class, together with the variables and other items that the class contains. (You will learn more about these items in later chapters.) In the drop-down list box, click showFloatValue(), and the cursor will move directly to the showFloatValue method in the class.

The showFloatValue method runs when you click the float type in the list box. This method contains the following three statements:

```
float variable;
variable=0.42F;
value.Text = "0.42F";
```

The first statement declares a variable named variable of type float.

The second statement assigns variable the value 0.42F. (The F is a type suffix specifying that 0.42 should be treated as a float value. If you forget the F, the value 0.42 is treated as a double and your program will not compile, because you cannot assign a value of one type to a variable of a different type without writing additional code—C# is very strict in this respect.)

The third statement displays the value of this variable in the value text box on the form. This statement requires a little bit of your attention. The way in which you display an item in a text box is to set its Text property. Notice that you access the property of an object by using the same “dot” notation that you saw for running a method. (Remember Console.WriteLine from Chapter 1?) The data that you put in the Text property must be a string (a sequence of characters enclosed in double quotation marks) and not a number. If you try to assign a number to the Text property, your program