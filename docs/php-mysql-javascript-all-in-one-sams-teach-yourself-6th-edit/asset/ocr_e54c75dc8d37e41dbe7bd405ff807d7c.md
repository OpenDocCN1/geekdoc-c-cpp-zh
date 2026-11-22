Q. Why can't I just build my entire storefront in JavaScript? Wouldn't that be better?

A. It is possible to create an entire online shopping cart experience using only HTML and JavaScript, but that store could be hacked pretty easily since customers could change the prices on the front end (among other nefarious actions). It's better to use JavaScript for interactivity and enhancement and keep the storefront features in the PHP and the database.

# Workshop

The Workshop is designed to help you review what you've learned and begin putting your knowledge into practice.

# Quiz

+   1. Which PHP function was used to uppercase the category title strings?
+   2. Why don't the `store_item_size` and `store_item_color` tables contain any unique keys?
+   3. Why do you continue to use `mysqli_real_escape_string()` on values that will be used in database queries?

# Answers

+   1. `strtoupper()`
+   2. Presumably, you will have items with more than one color and more than one size. Also, items may have the same colors or sizes, so the `item_color` and `item_size` fields must not be primary or unique either.
+   3. You should use `mysqli_real_escape_string()` to ensure values from the user that will be used in database queries are safe to use, no matter if you've created one script, 10 scripts, or 100.

# Exercises

+   - Create three more categories, with an item or two in each, by issuing queries of your own in MySQL.
+   - Create some images (or use Creative Commons licensed images) for each of the items in your store and then put them in an `images` directory on your server. Doing so necessitates one change to the `showitem.php` script (or to the `seestore_with5.php` script if you used the JavaScript carousel): adding the `image` directory to the file path of the generated `` tag.