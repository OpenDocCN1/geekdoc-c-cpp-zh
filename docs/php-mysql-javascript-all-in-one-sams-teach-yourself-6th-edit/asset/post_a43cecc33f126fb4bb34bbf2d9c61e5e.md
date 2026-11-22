
![](img/fd1a045802321d7c8ab685a617971216_550_0.png)

**FIGURE 20.3** The baseball hat item page.

That's all there is to creating a simple item display that pulls information out of a database.

## Using JavaScript with an Online Storefront

One of the biggest challenges to online stores is convincing customers to stay on the site long enough to purchase something. Every time a customer has to take an action, they have an opportunity to abandon the purchase. To prevent this, many online stores show as much information as possible without requiring any action on the part of the customer beyond clicking the Buy button.

In the simple store catalog interface you've created in this chapter, there are several steps before a customer can purchase an item: the customer must choose a category, then choose the item, then alternately a size and color, and then click to purchase or add to a shopping cart (the latter are outside of the scope of this chapter). By removing just one of those steps, you can reduce the abandonment rate and increase sales. And an easy way to do that is to redesign the category lists with a slideshow of the items displayed directly rather than after a click. Figure 20.4 shows how the store might change if you changed the display to a JavaScript slideshow, also referred to as a carousel.

![](img/fd1a045802321d7c8ab685a617971216_551_0.png)

FIGURE 20.4 The store using carousels for the categories.

Although you can create your own carousel from scratch using JavaScript, there are many free and open source options that are much easier to use. For this example, I installed Kevin Batdorf's Liquid Slider, found at https://github.com/KevinBatdorf/liquidslider. This slider has the advantage of being responsive and can include heading tabs as well as slider arrows to make the carousel more usable.

To use this slider library, you must download the library files and place them on your web server, then reference them in your script. Typically when you use third-party libraries they will include documentation for getting started, and this particular slideshow library is no different—at https://github.com/KevinBatdorf/liquidslider you will find download, installation, and sample use instructions.

After downloading the library and putting it in a directory called liquidslider in my web server document root, I then modified the seestore.php script to display the items directly on the category page in a slideshow format. Listing 20.3 shows this new script.

### LISTING 20.3 Store Modified to Use a Slideshow

```php
<?php
//connect to database
$mysqli = mysqli_connect("localhost", "testuser", "somepass", "testDB");

$display_block = "<h1>My Categories</h1>";
$display_block .= "<p>Scroll through the items in each category.</p>";

//show categories first
$get_cats_sql = "SELECT id, cat_title, cat_desc FROM store_categories
ORDER BY cat_title";
$get_cats_res = mysqli_query($mysqli, $get_cats_sql)
or die(mysqli_error($mysqli));

if (mysqli_num_rows($get_cats_res) < 1) {
$display_block = "<p><em>Sorry, no categories to browse.</em></p>";
} else {
while ($cats = mysqli_fetch_array($get_cats_res)) {
$cat_id = $cats['id'];
$cat_title = stripslashes($cats['cat_title']);
$cat_desc = stripslashes($cats['cat_desc']);

$display_block .= "<h2>$cat_title.</h2><p>$cat_desc.</p>";

//get items
$get_items_sql = "SELECT id, item_title, item_price, item_desc,
item_image FROM store_items WHERE cat_id = ".$cat_id."
ORDER BY item_title";
$get_items_res = mysqli_query($mysqli, $get_items_sql)
or die(mysqli_error($mysqli));

if (mysqli_num_rows($get_items_res) < 1) {
$display_block = "<p><em>Sorry, no items in this category.</em></p>";
} else {
$display_block .= "<section class=\"liquid-slider\" id=\"main-slider.$cat_id\">";

while ($items = mysqli_fetch_array($get_items_res)) {
$item_id = $items['id'];
$item_title = stripslashes($items['item_title']);
$item_price = $items['item_price'];
$item_img = $items['item_image'];
$item_desc = $items['item_desc'];

$display_block .= <<<END_OF_TEXT

45: <div>
46: <h2 class="title">$item_title</h2>
47: <p>
48: <img src="$item_img" alt="$item_title" style=" float: left;
49: margin-right:0.5em;">
50: $item_desc
51: </p>
52: <p>Price: $item_price</p>
53: <p><a href="sestore.php?cat_id=$cat_id"><button id="">Buy Now</button></a></p>
54: </div>
55: END_OF_TEXT;
56: }
57: 
58: $display_block .= <<<END_OF_TEXT
59: </section>
60: <script type="text/javascript">
61: $(function(){
62: $('#main-slider.$cat_id').liquidSlider({
63: dynamicTabs: false,
64: hoverArrows: false
65: });
66: });
67: </script>
68: END_OF_TEXT;
69: 
70: 
71: //free results
72: mysqli_free_result($get_items_res);
73: }
74: }
75: 
76: //free results
77: mysqli_free_result($get_cats_res);
78: 
79: //close connection to MySQL
80: mysqli_close($mysqli);
81: ?>
82: <!DOCTYPE html>
83: <html lang="en">
84: <head>
85: <title>My Categories</title>
86: <link rel="stylesheet" href="liquidslider/css/liquid-slider.css">
87: <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
88: <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-easing/1.4.1/jquery.easing.min.js"></script>
90: <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery.touchswipe/1.6.18/jquery.touchSwipe.min.js"></script>
92: <script src="liquidslider/js/jquery.liquid-slider.min.js"></script>
93: </head>
94: <?php echo $display_block; ?>
95: </html>
```

As you look through the code in Listing 20.3, you will see a number of changes from Listing 20.1. On line 6, the introductory text changed to indicate that you can browse the items in each category by scrolling through them. After each category is displayed with a title and description in line 22, you go right to the SQL statement to get all the items in the category, since no click and backend request is necessary to “open” the category as there was before.

In lines 34-35, a new HTML element is placed; this element will hold the slider contents that will be built up next by fetching the item results and displaying them in a <div> created in lines 44-55. This <div> now includes all item information so that the user can see it while scrolling on the single page you’ve displayed. In lines 58-68, the slider script is initialized and ready for action when the user clicks on one of the arrows that will be displayed on the page.

After the PHP code is finished out in line 81, there are a few changes to the HTML in lines 86-90. In these lines, you link to the slider’s CSS file, as well as to a few other script libraries that are necessary for the functionality to be complete.

## Summary

In this chapter, you applied your basic PHP and MySQL knowledge to the creation of a storefront display. You learned how to create the database table and scripts for viewing categories, item lists, and single items. You also saw how integrating a third-party JavaScript library to adjust how the page displays and interacts with customers can make the whole application more usable and appealing.

## Q&A

Q. In the item detail record, you use single filenames in the item_image field. What if I want to link to items on a different server?

A. You can enter a URL in the item_image field, as long as you define the field to hold a long string such as a URL.

Q. Why can't I just build my entire storefront in JavaScript? Wouldn't that be better?

A. It is possible to create an entire online shopping cart experience using only HTML and JavaScript, but that store could be hacked pretty easily since customers could change the prices on the front end (among other nefarious actions). It's better to use JavaScript for interactivity and enhancement and keep the storefront features in the PHP and the database.

## Workshop

The Workshop is designed to help you review what you've learned and begin putting your knowledge into practice.

## Quiz

- 1. Which PHP function was used to uppercase the category title strings?
- 2. Why don't the `store_item_size` and `store_item_color` tables contain any unique keys?
- 3. Why do you continue to use `mysqli_real_escape_string()` on values that will be used in database queries?

## Answers

- 1. `strtoupper()`
- 2. Presumably, you will have items with more than one color and more than one size. Also, items may have the same colors or sizes, so the `item_color` and `item_size` fields must not be primary or unique either.
- 3. You should use `mysqli_real_escape_string()` to ensure values from the user that will be used in database queries are safe to use, no matter if you've created one script, 10 scripts, or 100.

## Exercises

- Create three more categories, with an item or two in each, by issuing queries of your own in MySQL.
- Create some images (or use Creative Commons licensed images) for each of the items in your store and then put them in an `images` directory on your server. Doing so necessitates one change to the `showitem.php` script (or to the `seestore_with5.php` script if you used the JavaScript carousel): adding the `image` directory to the file path of the generated `` tag.
