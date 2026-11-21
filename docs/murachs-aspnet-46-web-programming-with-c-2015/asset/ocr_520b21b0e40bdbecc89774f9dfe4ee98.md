# Before you do the exercises for this book...

If you haven't already done so, you need to install the software that's required for this book as well as the downloadable applications. Appendix A shows how to do that.

# Exercise 2-1 Build the Future Value application

This exercise guides you through the development of the Future Value application that's presented in this chapter. This will give you a chance to experiment with the many features that Visual Studio offers.

# Start, close, and open the web application

+   1. Start a web application with the Empty template as shown in figures 2-1 and 2-2. Name the application Ex02FutureValue and store it in the C:\aspnet46_cs directory.
+   
+   2. Add a web form as shown in figure 2-3 and name it Default.aspx.
+   
+   3. Add a folder named Images to your project and add the MurachLogo.jpg file to it using the techniques in figure 2-5. The jpg file is in the C:\aspnet46_cs directory.
+   
+   4. Close the application as shown in figure 2-6, saving changes if you're prompted to. Then, open the application again as shown in this figure.

# Use the Web Forms Designer to build the form

+   5. Open the Default.aspx web form and switch to Source view. Type “Chapter 2: Future Value” in the title element in the head section of the HTML.
+   
+   6. Move the cursor to the end of the opening body tag and press the Enter key to create a new line. Next, drag the Murach logo file from the Images folder in the Solution Explorer to the new line. That should create an img element with a properly coded src attribute. Now, add an alt attribute to this element with “Murach Logo” as its value, and switch to Design view to see the changes.
+   
+   7. Switch to Source view, place the insertion point after the img element, and add an h1 element that has “401K Future Value Calculator” as its content.
+   
+   8. Switch to Design view to see this change. Then, run the form in the default browser by pressing F5. That automatically saves the changes to the Default.aspx file. After your form is displayed in the default browser, close the browser. If your default browser is Internet Explorer, this should stop the application.
+   
+   9. Return to Visual Studio. If the Toolbox isn’t available, that means the web form is still running. So, click the Stop Debugging button in the Debug toolbar to stop the application.
+   
+   10. In Source view, place the insertion point inside the div tags. Then, in Design view, use the techniques in figure 2-8 to add a table that provides for six rows and two columns. Next, add the text shown in the first four rows to the first column of the table. Then, drag the right boundary of the first column to reduce its width as shown in this figure.