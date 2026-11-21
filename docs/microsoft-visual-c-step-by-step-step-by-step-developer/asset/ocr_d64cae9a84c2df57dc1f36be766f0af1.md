7. On the **Debug** menu, select **Start Without Debugging** to build and run the application. Verify that the console window displays the following messages:

```
July 4 2021
Value of copy is July 4 2021
New value of weddingAnniversary is August 4 2021
Value of copy is still July 4 2021
```

The first message displays the initial value of the weddingAnniversary variable (July 4 2021). The second message displays the value of the weddingAnniversaryCopy variable. You can see that it contains the same date held in the weddingAnniversary variable (July 4 2021). The third message displays the value of the weddingAnniversary variable after changing the month to August (August 4 2021). The final statement displays the value of the weddingAnniversaryCopy variable. Notice that it has not changed from its original value of July 4 2021.

If Date were a class, creating a copy would reference the same object in memory as the original instance. Changing the month in the original instance would therefore also change the date referenced through the copy. You’ll verify this assertion in the following steps.

8. Press **Enter** and return to Visual Studio 2022.

9. Display the Date.cs file in the Code and Text Editor window.

10. Change the Date structure to a class, as shown in bold in the following code example:

```
class Date
{
    ...
}
```

11. On the **Debug** menu, select **Start Without Debugging** to build and run the application again. Verify that the console window displays the following messages:

```
July 4 2021
Value of copy is July 4 2021
New value of weddingAnniversary is August 4 2021
Value of copy is still August 4 2021
```

The first three messages are the same as before. However, the fourth message shows that the value of the weddingAnniversaryCopy variable has changed to August 4 2021.

12. Press **Enter** and return to Visual Studio 2022.