Of course, you're quite free to enter the declarations for these members manually, directly into the code, if you want. You always have the choice of whether you use the automation provided by the IDE. You can also manually delete anything that was generated automatically, but don't forget that sometimes, both the .h and .cpp file will need to be changed. It's a good idea to save all the files whenever you make manual changes, as this will cause the information in Class View to be updated.

If you look in the Box.cpp file, you'll see that the Wizard has also added an initialization list to the constructor definition for the data members you have added, with each variable initialized to 0. You'll modify the constructor to do what you want next.

# DEFINING THE CONSTRUCTOR

You need to change the declaration of the no-arg constructor in the class definition so that it has arguments with default values, so modify it to:

```
explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0);
```

Now, you're ready to implement it. Open the Box.cpp file, if it isn't open already, and modify the constructor definition to:

```
CBox::CBox(double lv, double wv, double hv)
{
    lv = lv < 0.0 ? 1.0 : lv;        // Ensure positive
    wv = wv < 0.0 ? 1.0 : wv;        // dimensions for
    hv = hv < 0.0 ? 1.0 : hv;        // the object

    m_Length = lv > wv ? lv : wv;    // Ensure that
    m_Width = wv < lv ? wv : lv;    // length >= width
    m_Height = hv;
}
```

Remember that the initializers for the parameters to a member function should only appear in the member declaration in the class definition, not in the definition of the function. If you put them in the function definition, your code will not compile. You've seen this code already, so I won't discuss it again. It would be a good idea to save the file at this point by clicking on the Save toolbar button. Get into the habit of saving the file you're editing before you switch to something else. If you need to edit the constructor again, you can get to it easily by either double-clicking its entry in the lower pane on the Class View tab, or selecting it from the right drop-down menu above the pane displaying the code.

You can also get to a member function's definition in a .cpp file or to its declaration in a .h file directly by right-clicking its name in the Class View pane and selecting the appropriate item from the context menu that appears.

# ADDING FUNCTION MEMBERS

You need to add all the functions you saw earlier to the CBox class. Previously, you defined several function members within the class definition, so that these functions were automatically inline. You can achieve the same result by entering the code in the class definition for these functions manually, or you can use the Add Member Function Wizard.