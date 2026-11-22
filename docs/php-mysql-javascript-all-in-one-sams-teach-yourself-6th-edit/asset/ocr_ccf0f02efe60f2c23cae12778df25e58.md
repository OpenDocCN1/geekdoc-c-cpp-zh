seen. After you add a variable to the `$_SESSION` superglobal, you can still change its value at any time during the execution of your script, but the altered value is not reflected in the global setting until you reassign the variable to the `$_SESSION` superglobal.

The example in Listing 14.4 demonstrates the process of manually adding variables to the `$_SESSION` superglobal. This example is not very flexible, however. Ideally, you should be able to register a varying number of values. You might want to let users pick products from a list, for example. In this case, you can use the `serialize()` function to store an array in your session.

Listing 14.6 creates a form that allows a user to choose multiple products. You use the session variables to create a rudimentary shopping cart.

# LISTING 14.6 Adding an Array Variable to a Session Variable

```
1. <?php
2. session_start();
3. ?>
4. <!DOCTYPE html>
5. <html lang="en">
6. <head>
7. <title>Storing an array with a session</title>
8. </head>
9. <body>
10. <h1>Product Choice Page</h1>
11. <?php
12. if (isset($_POST['form_products'])) {
13. if (!empty($_SESSION['products'])) {
14. $Products = array_unique(
15. array_merge(unserialize($_SESSION['products']),
16. $_POST['form_products']));
17. $_SESSION['products'] = serialize($Products);
18. } else {
19. $_SESSION['products'] = serialize($_POST['form_products']);
20. }
21. echo "<p>Your products have been registered.</p>";
22. }
23. ?>
24. <form method="post" action="<?php echo $_SERVER['PHP_SELF']; ?>">
25. <p><label for="form_products">Select some products:</label><br>
26. <select id="form_products" name="form_products[]" multiple="multiple" size="3">
27. <option value="Sonic Screwdriver">Sonic Screwdriver</option>
28. <option value="Tardis 2000">Tardis 2000/Option>
29. <option value="Jelly Baby">Jelly Baby</option>
30. <option value="Oscillating Overdrive">Oscillating Overdrive</option>
31. <option value="Transporter bracelet">Transporter bracelet</option>
32. </select></p>
33. <button type="submit" name="submit" value="choose">Submit Form</button>
```