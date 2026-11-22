Figure 15.4 shows this form in action. The Display button has been clicked, and the pop-up window shows the results. Although this is not the most exciting example of client-side form interaction, it clearly shows the basics that form a foundation for later work.

![](bbox=[0.09, 0.2, 0.75, 0.56])

FIGURE 15.4
Displaying data from a form in a pop-up window.

# Accessing Form Elements with PHP

To emphasize the process of communicating between a static HTML form and a back-end processing script, let's keep the HTML separate from the PHP code. Listing 15.3 builds a simple HTML form.

# LISTING 15.3 A Simple HTML Form

```
1: <!DOCTYPE html>
2: <html>
3: <head>
4: <title>A simple HTML form</title>
5: </head>
6: <body>
7: <form method="post" action="send_simpleform.php">
8: <p><label for="user">Name:</label><br>
```