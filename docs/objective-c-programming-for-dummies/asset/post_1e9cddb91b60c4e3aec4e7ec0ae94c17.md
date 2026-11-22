
The right side of the pane shows the Events pane (the check marks indicate events for which settings are set), whereas the left side shows the possible actions for an event.

- 3. Select Run Generates Output in the left column and then choose the Show, Hide, or If No Output Hide option from the Debug area pop-up menu to the left of the debugger in the right pane.

This step controls what appears while you run your app. By default, you’ll find that the check box for showing the debugger in the Debug area is selected. (See Chapter 8 for more about debugging.)

- 4. Select other options from the left column (perhaps Build Starts, Build Generates New Issues, Build Succeeds, or Build Fails) and experiment with the options available.

You can link an event with playing a sound (something I like to do) or have an event trigger the Xcode icon bouncing up and down in the Dock. You can change many options in the Behaviors pane — too many to cover in this chapter! But take a look through them and experiment — they can make your life much easier.

Figure 2-23 shows the behaviors I have chosen if the run pauses. (By pause, I mean the run hits, say, a breakpoint; I cover breakpoints in Chapter 8.) I like to have a sound inform me in case I’m busy daydreaming (submarine seems like the appropriate sound to play here).

![](img/c8314d682c4965b9dbd970a67d5e0ed1_72_0.png)

Figure 2-23 Setting behaviors.

Figure 2-24 shows the behaviors I have chosen if a build fails. I like to use a sound for this occurrence as well. I also want to have the Issue navigator display. (See Chapter 8 for more about the value and use of the Issue navigator.) I also want it to navigate to the first new issue.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_73_0.png)

Figure 2-24: Choosing a behavior for when a build fails.

- 5. Click the Downloads tab at the top of the Preferences window and then select Documentation in the segmented control.

- 6. Select the Check for and Install Updates Automatically check box and then click the Check and Install Now button.

This step ensures that the documentation remains up to date and enables you to load and access other documentation.

- 7. (Optional) Click the Fonts & Colors tab at the top of the Preferences window and use the options to change your workspace theme.

When I get bored, I sometimes change the theme to Midnight to get a black background.

- 8. (Optional) Click the Text Editing tab at the top of the Preferences window and set your text-editing preferences.

I set the Indent width to 2 in the Indentation settings to get as much code on a line as possible.

- 9. Click the red Close button in the upper-left corner of the window to close the Xcode Preferences window.

## Getting to Know the Xcode Text Editor

The main tool that you use to write code for an iOS or Mac OS application is the Xcode Text Editor. The Text Editor has a lot of great features, such as these:

- **Code Sense:** As you type code, you can have the Editor help out by inserting text that completes the name of whatever Xcode thinks you’re going to enter.

Using Code Sense can be really useful, especially if you are like me and forget exactly what the arguments are for a function. When Code Sense is active (it is by default), Xcode uses the text you typed, as well as the context within which you typed it, to provide suggestions for completing what it thinks you’re going to type. You can accept suggestions by pressing Tab or Return. You may also display a list of completions by pressing Escape.

Try typing NSL in the Editor view and see what happens.

- **Code folding:** With code folding, you can collapse code that you’re not working on and display only the code that requires your attention. You do this by clicking in the column to the left of the code you want to hide.

- **The Text Editor navigation bar (see Figure 2-25):** This navigation bar provides you with an easy way to navigate through the files in your project. These are shown in Figure 2-25. I explain more about them as you use them:
  - **Related Files Menu button:** Clicking this button displays a menu from which you can select files that Xcode corresponds to be related to the file you’re currently editing.
  - **Back and Forward buttons:** You can use these buttons to cycle through the different files you’ve viewed in the editor during your work.
  - **Project hierarchy buttons:** When you select a file from the Project navigator for display in the Text Editor, the Project path to the file is displayed in the navigation bar. (For instance, if you select main.m, you will see First Program (the Project), followed by First Program (the folder within the Project), followed by main.m, and finally followed by No Selection. This last item is the function that contains the cursor — if you click anywhere within the curly braces following the main function, you will see the last item change to main().

- **Launching a file in a separate window:** Double-click the filename in the Project navigator to launch the file in a new window. This enables you folks with big monitors, or multiple monitors, to look at more than one file at a time.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_75_0.png)

If you have any questions about what something does, just position the mouse pointer above the button and a tooltip explains it.

If you have never programmed before, some of this information may not make sense right away. But it makes sense as you do more coding while going through this book. I suggest that you come back to this section and the next two sections as you go through Chapter 6.

## Accessing Documentation

Like many developers, you may find yourself wanting to dig deeper when it comes to a particular bit of code. That’s when you really appreciate Xcode’s Quick Help, header file access, documentation window, Help menu, and Find tools. With these tools, you can quickly access the documentation for a particular class, method, or property.

For example, what if you had a burning desire to find out more about NSLog?

### Quick Help

Quick Help is an unobtrusive window that provides the documentation for a single symbol. It pops up inline, although you can use Quick Help as a symbol inspector (which stays open) by moving the window after it opens. You can also customize the display in Documentation preferences in Xcode preferences.

To get Quick Help for a symbol, press the Option key and click the symbol in the Text Editor (in this case, NSLog: see Figure 2-26).

![](img/c8314d682c4965b9dbd970a67d5e0ed1_75_1.png)

### The header file for a symbol

Headers are a big deal in code because they're the place where you find the class declaration, which includes all its instance variables and method declarations. (You find out about classes and headers in Chapter 6.) To get the header file for a symbol, press ⌘ and click the symbol in the Text Editor (for example, see Figure 2-27, where I pressed ⌘ and then clicked NSLog).

![](img/c8314d682c4965b9dbd970a67d5e0ed1_76_0.png)

Figure 2-27: The header file that includes NSLog.

This works for your classes as well.

### Accessing Quick Help

You can quickly get summary information about any item in your source code by following this procedure:

- 1. Click the Hide or Show Utilities view button to display the Utilities view.
- 2. Click the Show Quick Help inspector to display the Quick Help available for selections in the Text Editor.
- 3. Select NSLog in the Text Editor.

You should see the Quick Help display, as shown in Figure 2-28. Clicking the links within the Quick Help brings you more information by using the Documentation panel of the Organizer window, as shown in Figure 2-29.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_77_0.png)

Figure 2-28: Quick Help for NSLog.

### Help menu

The Help menu search field also lets you search Xcode documentation, as well as open the Documentation window and Quick Help.

You can also right-click a symbol and get a pop-up menu that gives you similar options to what you see in the Help menu. This is shown in Figure 2-30.
