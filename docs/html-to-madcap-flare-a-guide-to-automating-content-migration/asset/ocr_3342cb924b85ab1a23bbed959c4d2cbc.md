```
$def->setAttribute("Link", $url );
$glossentry->appendChild($def);
$flare_doc->documentElement->appendChild($glossentry);
}
?>
```

# C.2. Creating a Print Glossary

The script in Example C.2 replaces the Flare 12 script in Example 7.7. The output file should be identical, regardless of the Flare version. As with the Flare 12 version, you pass the path to your Flare glossary file to this script as a parameter.

This script as a bit simpler than the Flare 12 version because it does not need to handle the SortAs attribute. You can see sample output from this script in Appendix D, Sample Glossary Output File for Print.

# Example C.2 – Script to create print glossary (version 11)

```
<?php
/**
* Linked glossary entries can't be output in
* PDF. This script creates a custom glossary page for PDF
* output. All glossary topic files must be in the same directory
* and this script must be executed from that directory.
* The styles for div.gloss_term and
* div.gloss_letter are in the page <head>.
* © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
* @param string $argv[1] The path to your flglo file
*/
$source = $argv[1];
//save to current directory
$dest = "pdf_glossary.html";
$doc = new DOMDocument();
$doc->formatOutput = true;
$doc->load($source);
$xpath = new DOMXPath($doc);
//find all glossary entries
$nodes = $xpath->query("//GlossaryEntry");
$arr = Array();
foreach ($nodes as $node){
	$value = getDefinition($node);
	$term = getNodeValues($node);
	$arr[$term] = $value;
}
ksort($arr, SORT_NATURAL | SORT_FLAG_CASE);
$new_doc = createPage($arr);
//Create in the directory where
//the glossary topic files are.
//This way any hrefs will be valid.
$new_doc->save($dest);
//end main
/**
* Iterate over node and return
```