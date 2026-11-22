4. Try to understand the meanings of these two new code lines and their functions, especially for three arguments in two functions.

# 5.4.4 Setup of the Include Path and Linking of the Static Library

Now you need to include the system header files by adding the include path into the project.

Refer to Section 5.3.3 in Lab5_3 part to add this include path into the project.

Now you can compile your program by going to the Project|Build target menu item. However, before you can download your program into the flash memory in the EVB, make sure that the debugger you are using is the Stellaris ICDI. You can do this checking as follows:

+   - Go to Project|Options for Target 'Target 1' menu item to open the Options wizard.

+   - On the opened Options wizard, click on the Debug tab.

+   - Make sure that the debugger shown in the Use: box is Stellaris ICDI. Otherwise you can click on the dropdown arrow to select this debugger from the list.

# 5.4.5 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

+   - Go to the Flash/Download menu item to download your program into the flash ROM.

+   - Go to the Debug/Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.

+   - Then go to the Debug/Run menu item to run your program.

As the project runs, what will happen if you press the user switch SW1 in the TM4C123GXL EVB? What will occur if you press and hold down the SW1 and press the position switch SW5 in the EduBASE Trainer? What will happen if you change the order of pressing these two switches?

Based on these results, try to answer the following questions:

+   - If you change the second argument's value in two NVIC_EncodePriority() functions above to make both equal, what will happen if you press two switches?

+   - What did you learn from this project?