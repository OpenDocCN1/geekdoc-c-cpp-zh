```
//create <h1> from $titles[$index]
$h = $new_doc->createElement('h1', $titles_array[$index]);
$h->setAttribute("class", "no_number");
$body_node->appendChild($h);

//check for text only
if ($node->childNodes->length == 1) { ⑦
    $p = $new_doc->createElement("p", $node->nodeValue);
    $body_node->appendChild($p);
} else {
    foreach ($node->childNodes as $sn) {
        $import = $new_doc->importNode($sn, true);
        $body_node->appendChild($import);
    }
}

//clean file name
$pattern = "/([\\/\\\\s_~;:\(\)\\\\\\\\.])/";
$value = preg_replace($pattern, "", $titles_array[$index]);
$value = strtolower($value);
$new_doc->save("gloss_entries/$value" . ".html"); ⑧
$index ++;

/**
 * Execute query and return node list
 * @param DOMDocument $doc   The DOMDocument
 * @param string      $query The query to execute
 * @return DOMNodeList
 */
function getNodes($doc, $query) {
    $xpath = new DOMXPath($doc);
    $ns = $doc->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
    } else {
        //remove "ns:"
        $query = str_replace("ns:", "", $query);
    }
    $nodes = $xpath->query($query);
    return $nodes;
}
?>
```

+   ① Pass the name of the HTML glossary file as a parameter.

+   ② This line creates a directory (gloss_entries) for the topic files.

+   ③ This XPath expression captures the glossary terms. The namespace prefix (ns:) is either used or discarded by the getNodes function, depending on whether the input has namespace prefixes.