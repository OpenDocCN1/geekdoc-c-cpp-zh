# # Exercise 8-1 Modify the Shopping Cart application

In this exercise, you'll modify and enhance the Shopping Cart application that's in figures 8-13 and 8-14. Although the way this application works isn't entirely realistic, this exercise will give you a chance to use cookies, session state, and caching.

# ## Open, review, and run the Shopping Cart application

+   1. Open the Ex08Cart web application that's in the aspnet46_cs directory, and review the code-behind files for the Order and CheckOut pages to see that they're like the ones in figure 8-14.
+   
+   2. Test the application to see how it works. To go to the CheckOut page, go first to the Cart page, then click its Check Out button. On the CheckOut page, enter a first name and last name and click on the Continue button. Note that this displays the Order page with a Welcome message displayed.
+   
+   3. Go back to the CheckOut page, and note that the first name and last name fields are empty. Then, enter a different first name and last name and click on the Continue button to see that the Welcome message has been changed. Now, stop the application and return to Visual Studio.
+   
+   4. Enable the trace feature for the Order page as described at the bottom of figure 8-1. Next, run the application and scroll down to see the number of bytes used for view state. Then, turn the trace feature off.

# ## Use cookies or session state to restore the data in the CheckOut page

+   5. Modify the code-behind file for the CheckOut page so the first and last name fields are restored when the user returns to this page by getting the data from the cookies that are created. Then, test this change. Remember, though, that the cookies have just a five minute life, so you may have to enter the first and last name fields again when you test this change.
+   
+   6. Test this change again. This time, make sure that the Welcome message is correct if you change the entry in the first name field after it has been restored from the cookie. In other words, if you change the field from Mary to Anne, the Welcome message should reflect that.
+   
+   7. Comment out the code for using cookies to restore the entries on the CheckOut page. Then, write new code that uses session state to store the first and last name entries after the user enters them, and to restore those entries when the user returns to this page. This should also let the user change the values in the restored entries and have the changes be reflected in the Welcome message. Now, test this change.

# ## Use caching to keep track of the hit count

+   8. In the code-behind file for the Order page, comment out the code that uses application state to keep track of the hit count. Then, write new code that uses caching to do that with a 5-minute life for the item, and test that change.
+   
+   9. When you're through testing and experimenting, close the application.