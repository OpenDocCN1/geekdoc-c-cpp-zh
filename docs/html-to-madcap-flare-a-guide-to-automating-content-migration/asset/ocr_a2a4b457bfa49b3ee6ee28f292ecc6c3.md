```
* © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
* @param string $argv[1] The HTML glossary file
*/

//get glossary file
$source = $argv[1];
$filename = "myglossary";
$d = new DOMDocument();
$d->load($source);
$xp = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if($ns) {
    $xp->registerNamespace("ns", $ns);
    /*>find all dt
    $nodelist = $xp->query('//ns:dt'); ①
} else {
    $nodelist = $xp->query('//dt');
}
if(! $nodelist->item(0)) {
    exit("Element not found.");
}

$flare_doc = makeRoot();
//loop through nodes
$counter = 0;
foreach($nodelist as $node){
    $id = $filename . ".Term" . $counter; ②
    createGlossaryEntry($node, $flare_doc, $id);
    $counter ++;
}

$flare_doc->save($filename . ".flglo"); ③
//end main
*/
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
*/
/**
* Create a glossary entry
* @param DOMNode $node The <dt> node holding the term
* @param DOMDocument $flare_doc The new document
* @param string $id The glossTerm identifier
*/
function createGlossaryEntry($node, $flare_doc, $id){ ④
    //node is a glossentry
    $glossentry = $flare_doc->createElement('GlossaryEntry');
    //always create popup
    $glossentry->setAttribute("TermClass", "Popup" ); ⑤
    //create Terms
    $terms = $flare_doc->createElement('Terms');
    //get text from node
$text = trim($node->nodeValue);
```