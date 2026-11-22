# Getting to Know the Xcode Text Editor

The main tool that you use to write code for an iOS or Mac OS application is the Xcode Text Editor. The Text Editor has a lot of great features, such as these:

+   **Code Sense:** As you type code, you can have the Editor help out by inserting text that completes the name of whatever Xcode thinks you’re going to enter.

Using Code Sense can be really useful, especially if you are like me and forget exactly what the arguments are for a function. When Code Sense is active (it is by default), Xcode uses the text you typed, as well as the context within which you typed it, to provide suggestions for completing what it thinks you’re going to type. You can accept suggestions by pressing Tab or Return. You may also display a list of completions by pressing Escape.

Try typing NSL in the Editor view and see what happens.

+   **Code folding:** With code folding, you can collapse code that you’re not working on and display only the code that requires your attention. You do this by clicking in the column to the left of the code you want to hide.

+   **The Text Editor navigation bar (see Figure 2-25):** This navigation bar provides you with an easy way to navigate through the files in your project. These are shown in Figure 2-25. I explain more about them as you use them:
+   * **Related Files Menu button:** Clicking this button displays a menu from which you can select files that Xcode corresponds to be related to the file you’re currently editing.
+   * **Back and Forward buttons:** You can use these buttons to cycle through the different files you’ve viewed in the editor during your work.
+   * **Project hierarchy buttons:** When you select a file from the Project navigator for display in the Text Editor, the Project path to the file is displayed in the navigation bar. (For instance, if you select main.m, you will see First Program (the Project), followed by First Program (the folder within the Project), followed by main.m, and finally followed by No Selection. This last item is the function that contains the cursor — if you click anywhere within the curly braces following the main function, you will see the last item change to main().

+   **Launching a file in a separate window:** Double-click the filename in the Project navigator to launch the file in a new window. This enables you folks with big monitors, or multiple monitors, to look at more than one file at a time.