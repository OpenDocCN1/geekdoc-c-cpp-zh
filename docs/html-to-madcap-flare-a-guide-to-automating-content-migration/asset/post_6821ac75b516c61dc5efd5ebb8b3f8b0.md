
<p>
Entities are typically used to represent characters that are not
available from the keyboard but they can also act as macros for
arbitrary sequences of characters. Within Flare you can use
variables to replace entities that function as macros.
</p>
</body>
</html>

Run this script in the directory that contains the files you want to import, and pass in the HTML glossary file name as the parameter.

## Example 7.4 – Script to create glossary topics

```php
<?php
/**
 * Turn the glossary HTML file into a series of
 * separate topic files. Store these files in the
 * gloss_topics directory.
 *
 * @copyright 2017 MadCap Solutions Corporation, CC-BY-NC-SA 4.0
 * @param string $argv[1] The glossary file name
 *
 */
$source = $argv[1];
if (!file_exists("gloss_entries")) {
    exec("mkdir gloss_entries");
}
$doc = new DOMDocument();
$doc->load($source);
$query = "//ns:dt";
$elements = getNodes($doc, $query);
//find all titles
$titles_array = Array();
foreach ($elements as $node) {
    //add title to array
    $titles_array[] = trim($node->nodeValue);
}
$query = "//ns:dl/ns:dd";
$nodes = getNodes($doc, $query);
$index = 0;
foreach ($nodes as $node) {
    $new_doc = new DOMDocument();
    $new_doc->formatOutput = true;
    $title = $titles_array[$index];
    //add a style link to the head below if required
    $new_glossary = "<?xml version=\"1.0\" encoding=\"utf-8\"?>
<html xmlns=\"http://www.w3.org/1999/xhtml\"
xmlns:MadCap=\"http://www.madcapsoftware.com/Schemas/MadCap.xsd\">
<head>
<title>$title</title>
</head>
</html>
";
    $new_doc->loadXML($new_glossary);
    $ns = "http://www.w3.org/1999/xhtml";
    $body_node = $new_doc->createElementNS($ns, 'body');
    $new_doc->documentElement->appendChild($body_node);
    //create <h1> from $titles[$index]
    $h = $new_doc->createElement('h1', $titles_array[$index]);
    $h->setAttribute("class", "no_number");
    $body_node->appendChild($h);

    //check for text only
    if ($node->childNodes->length == 1) {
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
    $new_doc->save("gloss_entries/$value" . ".html");
    $index++;
}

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

- ① Pass the name of the HTML glossary file as a parameter.
- ② This line creates a directory (gloss_entries) for the topic files.
- ③ This XPath expression captures the glossary terms. The namespace prefix (ns:) is either used or discarded by the getNodes function, depending on whether the input has namespace prefixes.
- 4 This array will hold the glossary terms.
- 5 This XPath expression captures the term definitions.
- 6 Create a topic page for the current glossary term. You must include the XML declaration, but you don’t need to define the MadCap namespace; Flare will add it if it is not present.
- 7 If there is only one child node, it must be a text node, so wrap it in a <p> tag. Otherwise, append the contents as is.
- 8 Create a file name by removing spaces and unwanted characters from the term and adding the directory name: gloss_terms.

Run this script in the directory that contains the HTML glossary file. It creates a directory named gloss_terms and places the individual glossary topic files in that directory. This directory will be imported when you import the parent directory.

## 7.3. Creating a Flare glossary

You can create a Flare glossary file by mapping the structure of an HTML glossary file. The script in Example 7.5 creates a Flare glossary file named myglossary.flglo that links to the topic files created by Example 7.4. Both scripts use the same HTML glossary file as input.

Although you can create topic files in any directory, for Flare to use them as glossary topics, they must be in a subtopic named gloss_entries in the directory you plan to import your project. Once imported, the path will be /Content/dir_name/gloss_entries/, where dir_name is the name of the directory you plan to import. This directory can have any name; the script will capture the directory name using the getcwd function. Example 7.5 creates the topic file names the same way Example 7.4 creates them, so the glossary references should match the glossary topic file names.

## Example 7.5 – Script to create a Flare glossary

```php
<?php
/**
 * Create a Flare glossary (.flglo) file of
 * links to glossary topics from an HTML
 * <dl>.
 *
 * © 2017 Moneris Solutions Corporation, CC-BY-NC-SA 4.0
 * @param string $argv[1] The HTML glossary file
 */

//get glossary file
$source = $argv[1];
$filename = "myglossary";
$d = new DOMDocument();
$d->load($source);
$xp = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if ($ns) {
    $xp->registerNamespace("ns", $ns);
    // find all dt
    $nodelist = $xp->query('//ns:dt');
} else {
    $nodelist = $xp->query('//dt');
}
if (! $nodelist->item(0)) {
    exit("Element not found.");
}

$flare_doc = makeRoot();
//loop through nodes
$counter = 0;
foreach ($nodelist as $node) {
    $id = $filename . ".Term" . $counter;
    createGlossaryEntry($node, $flare_doc, $id);
    $counter++;
}

$flare_doc->save($filename . ".flglo");
//end main
/**
 * Create a DOMDocument with a root node
 * @return DOMDocument
 */
function makeRoot() {
    $flare_doc = new DOMDocument();
    //create document with CatapultToc root
    $root = $flare_doc->createElement('CatapultGlossary');
    $flare_doc->appendChild($root);
    return $flare_doc;
}

/**
 * Create a glossary entry
 * @param DOMNode $node The <dt> node holding the term
 * @param DOMDocument $flare_doc The new document
 * @param string $id The glossTerm identifier
 */
function createGlossaryEntry($node, $flare_doc, $id) {
    //node is a glossentry
    $glossentry = $flare_doc->createElement('GlossaryEntry');
    //always create popup
    $glossentry->setAttribute("TermClass", "Popup");
    //create Terms
    $terms = $flare_doc->createElement('Terms');
    //get text from node
    $text = trim($node->nodeValue);
    $term = $flare_doc->createElement('Term', $text);
    //add Stem and IgnoreCase
    //$glossentry->setAttribute('Stem', "True");
    //$glossentry->setAttribute('IgnoreCase', "true");
    //unique id for GlossTerm attribute
    $glossentry->setAttribute('glossTerm', $id);
    $terms->appendChild($term);
    $glossentry->appendChild($terms);
    //create definition
    $def = $flare_doc->createElement('Definition');
    //clean file name
    $pattern = "/([^\/\s_~.;:\\(|\)])/";
    $value = preg_replace($pattern, "", $text);
    $value = strtolower($value);
    //get current dir
    $current_dir = basename(getcwd());
    $url = "/Content/$current_dir/gloss_entries/" . $value . ".html";
    $def->setAttribute("Link", $url);
    $glossentry->appendChild($def);
    $flare_doc->documentElement->appendChild($glossentry);
}
?>
```

- 1. XPath expression to select all of the <dt> tags.
- 2. Generate a unique identifier for the glossTerm attribute.
- 3. Save the output to a glossary file called myglossary.flglo. Flare glossaries use the extension .flglo and must be placed in the Project\Glossaries directory.
- 4. This function performs all the work, adding each <GlossaryEntry> to the glossary file.
- 5. This script creates Popup type glossary entries. If no value is assigned to the TermClass, it defaults to Popup.
- 6. The default value for the Stem and IgnoreCase attributes is false. Uncomment these two lines to set them to true. Note that you cannot set IgnoreCase false if Stem is set to true. These attributes apply to Flare 12 and later releases only.
- 7. Remove spaces and other non-alphabetic characters from the file name and add the .html extension. This code is copied from Example 7.4, ensuring that the file names match.
