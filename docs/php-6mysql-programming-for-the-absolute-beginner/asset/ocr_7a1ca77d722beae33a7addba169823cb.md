thing without minor coercion. You can use a technique called type casting to resolve this problem.

```
if ((string)$xml->title == "main"){
```

This version of the code forces the value from $xml->title into a string representation so it can be compared correctly.

# Using a foreach Loop on a Node

Much of the time you work with XML through various looping structures. Since XML code consists of name-value structures, it won’t surprise you to find associative arrays especially helpful. The following code steps through a simple XML file and extracts the name and value of every tag evident from the top layer.

```
print "<h3>Extract as an array</h3>\n";
foreach ($xml->children() as $name => $value){
print "<b>$name:</b> $value<br />\n";
}
// end foreach
```

The reference to $xml->children() is a call to the $xml simpleXML object’s children() method. This method returns an array of all the nodes belonging to $xml. Each of the elements in the array is a new simpleXML object with all the same methods as $xml. Since the children() method returns an array of values, I can use the foreach loop to conveniently step through each element of the array. Using the foreach loop’s associative variant (described in Chapter 5) allows access to the document’s name/value pairs.

Each time through the loop, the current tag is stored in $name and its associated value is stored in $value. This allows me to rapidly print all the data in the XML element according to whatever format I want.

# Manipulating More Complex XML with the simpleXML API

The features demonstrated in the XMLdemo are enough for working with the extremely simple XML variant used in the XCMS system, but you will want to work with more complex XML files with multiple tags. As an example, consider the following code, which could be used in an XML-enabled form of the quiz program featured in Chapter 6, “Working with Files.”

```
<?xml version="1.0" encoding="utf-8"?>
<test>
<problem type="mc">
<question>What is your name?</question>
```