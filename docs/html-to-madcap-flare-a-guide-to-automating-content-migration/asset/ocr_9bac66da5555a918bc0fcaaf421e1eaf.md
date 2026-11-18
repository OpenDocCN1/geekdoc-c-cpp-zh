<MadCap:xref href="report.codes.html#table.codes">"Codes Table"</MadCa

Example 9.7 identifies source anchors using the same technique employed in Section 7.5, “Creating <MadCap:glossaryTerm> tags”. However, instead of selecting only links that point to anchors in the HTML glossary file, this script selects all local source anchors: those where the `href` attribute does not include a URI scheme. You can also choose whether to have the script select all local links or only links without anchors.

# Example 9.7 – Script to create cross-references

```
<?php
/**
 * Replace hrefs with xrefs. This script
 * converts any internal hrefs:
 * <a href="page">"Text"</a>
 * to:
 * <MadCap:xref href="page">"Text"</MadCap:xref>
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 */
$schemes = Array ("http", "https", "ftp", "mailto", "file", "javascript
//find all HTML files in the current directory
foreach (glob("/*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $changed = false;
    $d = new DOMDocument();
    $d->formatOutput = true;
    $d->load($file);
    $xpath = new DOMXPath($d);
    //get namespace
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
        //find all
        $elements = $xpath->query("//ns:a[@href]");
    } else {
        $elements = $xpath->query("//a[@href]");
    }
    if ($elements->item(0)) {
        foreach ($elements as $node) {
            $href = $node->getAttribute("href");
            //ignore external links
            $scheme = parse_url($href, PHP_URL_SCHEME);
            //exclude any anchors as well since they won't
            //necessarily work
            if (!in_array($scheme, $schemes) ) ( 2
            /*if (!in_array($scheme, $schemes) &&
            (strpos($href, "#") === false) ) */
            if ($node->textContent != "") { ( 3
                $xref = $d->createElement('MadCap:xref', $node->nodeValue);
                //set attribute
                $xref->setAttribute("href", $href);
                $parent = $node->parentNode;
                $parent->replaceChild($xref, $node);
                $changed = true;
            }
        }
    }
}
```