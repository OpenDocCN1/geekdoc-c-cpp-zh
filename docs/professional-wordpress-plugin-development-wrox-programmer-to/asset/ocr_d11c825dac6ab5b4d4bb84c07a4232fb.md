```
'http://example.com/script2.js',
 array( 'jquery-ui-tabs', 'jquery-ui-draggable' )
 });
 ?>
```

Here you have specified that the script depends on other scripts, which therefore need to be loaded before. These scripts are included in WordPress, so their handle is enough information. This single line outputs in the HTML document the following set of script includes :

```
<script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery/jquery.js?ver=1.4.2'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.core.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.tabs.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/wp-includes/js/jquery.ui.draggable.js?ver=1.7.3'></script>
 <script type="text/javascript">
 <script src='http://example.com/script2.js?ver=3.1'></script>
```

# Adding a Custom Script with a Version Number

Including version numbers with your scripts is often practical, and it is easy to accomplish.

```
<?php
 // Example 4: Add a custom script with version number
 function boj_js_add_script4() {
 wp_enqueue_script( 'boj3', 'http://example.com/script3.js', '', '1.3.3.7' );
 }
 ?>
```

This inserts the following bits to the document <head>:

```
<script type="text/javascript"
 src="http://example.com/script3.js?ver=1.3.3.7"></script>
```

If you maintain a plugin and update its JavaScript, keeping track of the version included is a good idea to avoid browser caching issues. Typically, you would, for instance, define a constant that holds the current plugin version and use this constant anywhere needed in your plugin.

# Adding Scripts in the Footer

By default, wp_enqueue_script() will output the corresponding <script> tag within the <head> of the resulting HTML document. Instead, you can elect to add it near the end of document with passing true as a last parameter:

```
<?php
 // Example 5: Add a custom script in the footer
 function boj_js_add_script5() {
```