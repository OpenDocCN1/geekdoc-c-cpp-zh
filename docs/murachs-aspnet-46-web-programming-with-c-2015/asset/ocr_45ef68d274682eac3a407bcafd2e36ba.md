# How security is used by the Shopping Cart application

![](bbox=[0.15, 0.105, 0.86, 0.7])

# Description

+   - When the user clicks the Check Out button from the Cart page, the browser is redirected to the first Check Out page using a secure connection.
+   - When the user clicks the Continue Checkout button from the first Check Out page, the browser is redirected to the second Check Out page and remains in the secure connection.
+   - When the user clicks the Accept Order button from the second Check Out page, the browser is redirected to the Confirmation page and remains in the secure connection.
+   - When the user clicks the Return to Order Page button from the Confirmation page, the browser is redirected to the Order page in an unsecured connection.