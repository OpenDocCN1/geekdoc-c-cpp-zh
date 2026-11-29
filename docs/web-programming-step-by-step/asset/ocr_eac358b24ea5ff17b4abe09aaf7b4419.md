```
```css
blockquote {
 font-style: italic;
}
body {
 background-color: white;
 padding: 1em 2em;
 font-family: Garamond, serif;
 font-size: 14pt;
}
```
```

# Example 5.79 Initial version of word.css

# Hit Counter

Now let's look at the hit counter. This is active web content, not just part of the static page; it changes each time the page loads. So we'll need to write some PHP code here. The basic idea is that we'll create a text file named `hits.txt` whose contents are an integer representing the number of hits to the page so far. Each time the page loads, we'll read the integer from the file, increment it, show it on the page, and write this incremented value back to the file. The code would look like the following:

```
```php
$hits = file_get_contents("hits.txt");
$hits++;
file_put_contents("hits.txt", $hits);
```
```

But the preceding code doesn't use very good style. We should put it into a function for structure, and we should make the file's name a constant so we can change it more easily in one place if necessary. Our function will read the number of hits, increment it, write the incremented value back to the file, and return the hit count. Also the previous code does not take into account that the file might not exist, such as the first time the page is loaded. We can check for this case with the `file_exists` function. The code in Example 5.80 implements the function for our hit counter. The code would go at the top of index.php.

```
```php
<?php
$HIT_COUNTER_FILENAME = "hits.txt";

// Reads hit count from disk, increments/writes it, and returns it.
function hit_counter() {
 global $HIT_COUNTER_FILENAME;
 if (file_exists($HIT_COUNTER_FILENAME)) {
 $hits = file_get_contents($HIT_COUNTER_FILENAME);
 } else {
 $hits = 0;
 }
 $hits++;
 file_put_contents($HIT_COUNTER_FILENAME, $hits);
 return $hits;
}
?>
```
```

# Example 5.80 Hit counter function

Now that we have a `hit_counter` function, we need to call it in the page body to display the hit counter on the page. We'll use a PHP expression block for this. The final paragraph with the ??? in Example 5.78 should be replaced with: