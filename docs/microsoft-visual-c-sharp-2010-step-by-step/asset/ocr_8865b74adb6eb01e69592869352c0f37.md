+   7. On the Debug menu, click Start Without Debugging to build and run the application. Verify that the console window displays the following messages:

```
July 4 2010
Value of copy is July 4 2010
New value of weddingAnniversary is July 4 2010
Value of copy is August 4 2010
```

The first message displays the initial value of the weddingAnniversary variable (July 4 2010). The second message displays the value of the weddingAnniversaryCopy variable. You can see that it contains a copy of the date held in the weddingAnniversary variable (July 4 2010). The third message displays the value of the weddingAnniversary variable after changing the month of the weddingAnniversaryCopy variable to August 4 2010. Notice that it has not changed from its original value of July 4 2010. The final message displays the value of the weddingAnniversaryCopy variable. You can see that this has changed to August 4 2010.

+   8. Press Enter and return to Visual Studio 2010.

+   9. Display the Date.cs file in the Code and Text Editor window.

+   10. Change the Date structure into a class, as shown in bold in the following code example:

```
class Date
{
    ...
}
```

+   11. On the Debug menu, click Start Without Debugging to build and run the application again. Verify that the console window displays the following messages:

```
July 4 2010
Value of copy is July 4 2010
New value of weddingAnniversary is August 4 2010
Value of copy is August 4 2010
```

The first two messages and the fourth message are the same as before. However, the third message shows that the value of the weddingAnniversary variable has changed to August 4 2010. Remember that a structure is a value type, and when you copy a value type variable you make a copy of all the data in the variable. However, a class is a reference type, and when you copy a reference type variable you copy a reference to the original variable. If the data in a class variable changes, all references to this variable see the changes.

+   12. Press Enter and return to Visual Studio 2010.

In this chapter, you have seen how to create and use enumerations and structures. You have learned some of the similarities and differences between a structure and a class, and you have seen how to define constructors to initialize the fields in a structure. You have also learned how to represent a structure as a string by overriding the ToString method.