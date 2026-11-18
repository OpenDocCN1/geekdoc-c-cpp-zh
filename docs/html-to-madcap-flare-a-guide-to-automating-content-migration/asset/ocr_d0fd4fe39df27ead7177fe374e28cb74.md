create name attributes. The script in Example 5.5 finds destination anchors that have an id attribute, but no name attribute, and adds a name attribute.

# Example 5.5 – Script to create bookmarks

```
<?php
/**
 * Create a name attribute for any anchor that has an id but
 * does not have a name.
 * Anchors with ids that do not have hrefs are destination anchors.
 * This script creates a Flare bookmark for use with a Flare xref.
 */
//find all HTML files in the current directory
foreach (glob("*.{xhtml,html,htm}", GLOB_BRACE) as $file) { ①
	$d = new DOMDocument();
	$d->load($file);
	$xpath = new DOMXPath($d);
	//get namespace
	$ns = $d->documentElement->namespaceURI;
	if ($ns) {
		$xpath->registerNamespace("ns", $ns);
		$Elements = $xpath->query("//ns:a[@id and not(@name)]"); ②
	} else {
		$Elements = $xpath->query("//a[@id and not(@name)]");
	}
if ($elements->item(0)) {
	foreach ($elements as $node) {
		$node->setAttribute("name", $node->getAttribute("id")); ③
		$d->save($File);
	}
}
}
?>
```

+   ① Select all of the HTML files in the current directory.

+   ② Find anchors that have an id attribute but not a name attribute.

+   ③ An id attribute must be unique. Setting the name attribute to the value of the id attribute guarantees that it will be unique.

Bookmarks are also useful if you are creating a PDF target – you can show bookmarks in a PDF reader's Bookmarks pane by setting the Include non-TOC bookmarks in the bookmarks pane option. For more information see Section 12.3, “Creating PDF targets”.