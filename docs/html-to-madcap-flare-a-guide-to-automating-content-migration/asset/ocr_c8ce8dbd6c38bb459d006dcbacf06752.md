```
```php
* Set class attribute for elements so they can be styled separately
* © 2017 Moneris Solutions Corporation, CC-BY-NC –SA 4.0
* @param string $argv[1] Element if not "table"
*/
if ($argc == 1){
    $tag = "table";
} else {
    $tag = $argv[1];
}
//find all HTML files in the current directory
foreach (glob("*.{xhtml,html,htm}", GLOB_BRACE) as $file){
    $d = new DOMDocument();
    $d->load($file);
    $xpath = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if($ns){
        $xpath->registerNamespace("ns", $ns);
        $query = "//ns:". $tag . "[not(@class)]";
    } else {
        $query = "//.". $tag . "[not(@class)]";
    }
    $elements = $xpath->query($query);
    if($elements->item(0)){
        foreach ($elements as $node) {
            //create attribute
            $node->setAttribute("class", "my".$tag);
        }
    }
    $d->save($file);
}
?>
```
```

+   1. If you do not pass a parameter, this function will create a class attribute with the value mytable for any table that doesn't already have a class attribute.

+   2. This query finds all the $tag elements that do not have a class attribute.

+   3. This code adds a class attribute with the value “my” concatenated with the tag name. The CSS declaration block for a table of this class would be: table.mytable { ... }. Styles in this scope only apply to a table with class="mytable". To style rows, headers, and columns in this table, use this CSS declaration table.mytable th, tr, td { ... }.

You can also use this script to add a class attribute to other elements. Simply pass the tag name as a parameter. For example, to add a class attribute with the value mydiv to any <div> tag that does not already have a class attribute, use the following command:

```
php /path/to/function_name.php div
```