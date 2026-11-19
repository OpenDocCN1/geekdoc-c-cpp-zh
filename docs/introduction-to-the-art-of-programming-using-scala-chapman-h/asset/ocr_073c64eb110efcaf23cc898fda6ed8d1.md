```
|
| } -> BorderPanel.Position.Center
| }
| }
scala> frame.visible = true
scala> frame.dispose
```

# 11.7.3 Exercises

+   1. Using three ComboBoxes and a TextField set up a little GUI where the user makes simple math problems. The ComboBoxes should be in a row with the first and third having numbers and the middle having math operators. When the user picks a different value or operation, the TextField should update with the proper answer.
+   
+   2. Write a GUI for a simple text editor. Use a TextArea for the main editing field and put in menu options to open and save files.
+   
+   3. Write a GUI that has a Table that can display the contents of a CSV file. You can take a normal spreadsheet and save to CSV format. You want to be able to load it in and have the values appear in your Table in the appropriate locations.
+   
+   4. Write tic-tac-toe with a 3x3 grid of buttons. Have something print when each is clicked.
+   
+   5. Write a GUI with one of each of the Component types mentioned in this chapter, excluding panels and panes. You can decide what, if anything, it does.
+   
+   6. Find bugs in the recipe script given in this chapter and fix them.
+   
+   7. Add menu options to the last table example for removing a row or a column and implement the code to carry out those operations.
+   
+   8. Make a GUI that has one Slider and one TextField. When the user moves the Slider, the value it is moved to should appear in the TextField.
+   
+   9. Write a GUI that has two ListViews with two Buttons in between them. The Buttons should say "Add" and "Remove".
+   
+   10. Write a GUI that has three CheckBoxes and a ListView. The CheckBoxes should be labeled "Uppercase", "Lowercase", and "Digits" for uppercase letters, lowercase letters, and the numeric digits. When the state of a CheckBox is altered, the ListView should be changed to show only the values for the things that are selected.
+   
+   11. Repeat the above exercise except use RadioButtons and have them in a ButtonGroup so that only one option can be selected at a time.

# 11.7.4 Projects

+   1. Write a functional calculator in a GUI. You need to have at least the basic four math operations. Feel free to put in other functionality as well.
+   
+   2. If you did project 5 (p.206) on parsing chemical equations, you might consider doing this problem as well. The chemical parser is not required for this, so you can start here if you want. In that problem, the chemical equation was converted to a system of