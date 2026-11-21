
- In Source view, IntelliSense and snippets help you enter the tags and attributes for HTML elements and web server controls. In Design view, the Toolbox makes it easy to add web server controls to a form and the Properties window helps you set the properties for the controls.

- ASP.NET provides validation controls that provide for both client-side and server-side data validation. For client-side validation, JavaScript must be enabled in the user’s browser, but most browsers have it enabled.

- When unobtrusive validation is used for a web site, ASP.NET will use a JavaScript library called jQuery for the validation. That option is on by default when you start a new web site.

- Visual Studio provides a Code Editor with IntelliSense and snippets that makes it easier to enter the C# statements for the event handlers and other methods that a web site requires.

- Three of the page events that can trigger an event handler are the Init, Load, and PreRender events. The first two are raised when a page is posted back to the server. The last one is raised right before the HTML is generated for a page.

- Four of the server control events that can trigger an event handler are the Click event for a button, the TextChanged event for a text box, the CheckedChanged event for a check box or radio button, and the SelectedIndexChanged event for a list.

- The IsPostBack property of a page can be used to tell whether a page is being posted back from a browser or loaded for the first time. The IsValid property of a page can be used to tell whether the validation controls have found that all of the entries are valid.

- If you try to run a web form that has syntax errors in the C# code, Visual Studio stops compiling the assembly and displays the errors in an Error List window.

- An exception occurs when ASP.NET can’t execute one of the statements in the C# code, even though it compiles without error. Then, you need to stop the application, find the cause of the exception, and fix it.

- If you view the source code while a page is displayed in a browser, you can see the hidden fields that are used for view state, the scripts that are used for data validation, and the HTML that’s generated for the server controls.

## Before you do the exercises for this book...

If you haven't already done so, you need to install the software that's required for this book as well as the downloadable applications. Appendix A shows how to do that.

## Exercise 2-1 Build the Future Value application

This exercise guides you through the development of the Future Value application that's presented in this chapter. This will give you a chance to experiment with the many features that Visual Studio offers.

## Start, close, and open the web site and use IIS Express for it

- 1. Start Visual Studio. If the Start Page is displayed, click its close button to close this page.
- 2. Start an empty file-system web site as shown in figure 2-1. It should be named Ex02FutureValue and stored in the C:\aspnet45_cs directory.
- 3. Add a web form as shown in figure 2-2 using the default name. Be sure that the Place Code in Separate File option is checked.
- 4. Add a folder named Images to your project and add the MurachLogo.jpg file to it using the techniques in figure 2-4. The jpg file is in the C:\aspnet45_cs directory, but you'll have to change the file type to Image Files or All Files (*.*) to see this file.
- 5. Close the web site using the technique in figure 2-5. Then, open the web site again using the Open Project dialog box that's shown in this figure. This shows that a solution file has been created for this web site.
- 6. Use FILE->Open->Web Site (or FILE->Open Web Site for VS Express) to display the Open Web Site dialog box. Then, click on Local IIS to see that the web site is an IIS Express web site.

## Use the Web Forms Designer to build the form

- 7. Open the Default.aspx web form and switch to Source view. Type “Chapter 2: Future Value” in the title element in the head section of the HTML.
- 8. Move the cursor to the end of the opening body tag and press the Enter key to create a new line. Next, drag the Murach logo file from the Images folder in the Solution Explorer to the new line. That should create an img element with a properly coded src attribute. Now, add an alt attribute to this element with “Murach Logo” as its value, and switch to Design view to see the changes.
- 9. Switch to Source view, place the insertion point after the img element, and add an h1 element that has “401K Future Value Calculator” as its content.
- 10. Switch to Design view to see this change. Then, run the form in the default browser by pressing the F5. That automatically saves the changes to the Default.aspx file. When the dialog box asks whether you want to modify the web.config file to enable debugging, click the OK button. After your form is displayed in the default browser, close the browser. If your default browser is Internet Explorer, this should stop the application.
- 11. Return to Visual Studio. If the Toolbox isn’t available, that means the web form is still running. So, click the Stop Debugging button in the Debug toolbar to stop the application.
- 12. In Design view, use the techniques in figure 2-8 to add a table that provides for six rows and two columns to the div element. Next, add the text shown in the first four rows to the first column of the table. Then, drag the right boundary of the first column to reduce its width as shown in this figure.
- 13. Switch to Source view to see the HTML for the table. Note that a style element has been added to the head section and class attributes have been added to the table element and some of the td elements. This HTML was generated when you reduced the width of the first column by dragging its boundary. Note too that non-breaking space characters (&nbsp;) have been generated for the empty td elements.
- 14. Switch to Design view and use the techniques in figure 2-9 to add the drop-down list, text boxes, label, and buttons shown in that figure to the table. Then, adjust the size of the label, text box, and buttons, but not the label, so the table looks the way you want it to.
- 15. Use the techniques of figure 2-9 and the summary in figure 2-10 to set the ID and Text properties of the controls. For the Clear button, also set the CausesValidation property to False.
- 16. Press F5 to run the application, and check the web form to make sure it looks the way it’s supposed to. Then, switch to Visual Studio and click the Stop Debugging button in the Debug toolbar.

## Add the validation controls

- 17. In Source view or Design view, add the validation controls for the text boxes as shown in figures 2-11 and 2-12.
- 18. In Design view, double-click outside the body of the web form to start an event handler for the Load event of the page in the code-behind file for the form. Then, turn off unobtrusive validation by adding the statement in the Load event handler shown in figure 2-13. IntelliSense makes this easy.
- 19. Press F5 to run the application. Then, test the field validators by leaving fields blank or entering invalid data. The validation will be done when the focus leaves a text box or when you click on the Calculate button.
- 20. Stop the application. Then, if necessary, fix any problems and test again. If, for example, validation is done when you click the Clear button, you can fix that by setting its CausesValidation property to False.

## Add the C# code and test as you go

- 21. Double-click outside of the body of the form to switch to the Code Editor. That will take you to the Load event handler that you started earlier.
- 22. Finish the code for the Load event handler as shown in figure 2-17, taking full advantage of the IntelliSense that's provided. Then, press F5 to compile and test this event handler. If any syntax errors are detected, use the techniques in this figure to fix them.
- 23. Switch back to Design view, and double-click on the Clear button to start an event handler for the Click event of that button. Then, clear the code for this event handler as shown in figure 2-17, and test again.
- 24. Enter the code for the CalculateFutureValue method that's shown in figure 2-17. When you're ready to add the for loop, right-click, select Visual C# from the shortcut menu, and select the for snippet. Then, finish the coding for this method.
- 25. Switch back to Design view, and double-click on the Calculate button to start an event handler for the Click event of that button. Next, enter the code for this event handler, but be sure to use the snippet for the if statement. This method should call the CalculateFutureValue method as in figure 2-17. Then, test this code.
- 26. If necessary, fix any design or coding problems that remain. When you're through, the application should work the way you want it to.

## Do more testing and experimenting

- 27. Set the EnableViewState property of the drop-down list to False, and test the application to see what happens. When an exception occurs, stop the application and reset the property.
- 28. Set the EnableClientScript property for all four validators to False so the validation will only be done on the server. Then, test the application to make sure that the validation still works. When you're through testing, end the application and reset these properties.
- 29. Run the application again, and use the technique in figure 2-19 to review the HTML that's sent to the browser. There, you can see the HTML that's generated for the web form, the input elements with the "hidden" type that are used for view state, and the script elements that contain the JavaScript that's used for client-side validation.
- 30. When you're through experimenting, close the project. Then, close Visual Studio.
