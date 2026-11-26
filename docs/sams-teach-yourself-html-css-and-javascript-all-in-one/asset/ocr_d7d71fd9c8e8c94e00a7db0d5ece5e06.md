# Q&A

Q. If I use JavaScript to add validation and other features to my form, can users with non-JavaScript browsers still use my form?

A. Yes, if you're careful. Be sure to use a Submit button rather than the submit action. Also, the server-side script might receive nonvalidated data, so be sure to include the same validation in the CGI script. Non-JavaScript users will be able to use the form, but won't receive instant feedback about their errors.

Q. Is there any way to create a large number of text fields without dealing with different names for all of them?

A. Yes. If you use the same name for several elements in the form, their objects will form an array. For example, if you defined 20 text fields with the name member, you could refer to them as member[0] through member[19]. This also works with other types of form elements.

Q. Is there a way to place the cursor on a particular field when the form is loaded or after my validation routine displays an error message?

A. Yes. You can use the field's focus() method to send the cursor there. To do this when the page loads, you can use the onLoad method in the <body> tag. However, there is no way to place the cursor in a particular position within the field.

# Workshop

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

# Quiz

+   1. What HTML code would you use to create a guestbook form that asks someone for his name and gender? Assume that you have a form-processing script set up at /scripts/formscript and that you need to include the following hidden input element to tell the script where to send the form results: `<input type="hidden" name="mailto" value="you@yoursite.com" />`
+   
+   2. If you created an image named submit.gif, how would you use it as the Submit button for the form you created in Question 1?
+   
+   3. Which of these attributes of a <form> tag determines where the data will be sent?
+      a. action
+      b. method
+      c. name