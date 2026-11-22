
thing without minor coercion. You can use a technique called type casting to resolve this problem.

```
if ((string)$xml->title == "main"){
```

This version of the code forces the value from $xml->title into a string representation so it can be compared correctly.

## Using a foreach Loop on a Node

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

## Manipulating More Complex XML with the simpleXML API

The features demonstrated in the XMLdemo are enough for working with the extremely simple XML variant used in the XCMS system, but you will want to work with more complex XML files with multiple tags. As an example, consider the following code, which could be used in an XML-enabled form of the quiz program featured in Chapter 6, “Working with Files.”

```
<?xml version="1.0" encoding="utf-8"?>
<test>
<problem type="mc">
<question>What is your name?</question>
<answerA>Roger the Shrubber</answerA>
<answerB>Galahad the pure</answerB>
<answerC>Arthur, King of the Britons</answerC>
<answerD>Brave Sir Robin</answerD>
<correct>C</correct>
</problem>
<problem type="mc">
<question>What is your quest?</question>
<answerA>I seek the holy grail</answerA>
<answerB>I'm looking for a swallow</answerB>
<answerC>I'm pinning for the fjords</answerC>
<answerD>I want to be a lumberjack</answerD>
<correct>A</correct>
</problem>
<problem type="mc">
<question>What is your favorite color?</question>
<answerA>Red</answerA>
<answerB>Green</answerB>
<answerC>Orange</answerC>
<answerD>Yellow. No, Blue!</answerD>
<correct>D</correct>
</problem>
<problem type="mc">
<question>What is your command?</question>
<answerA>I'm not to leave the room until you come and get him</answerA>
<answerB>I'm going with you</answerB>
<answerC>I'm not to let him enter the room</answerC>
<answerD>It seems daft to be guarding a guard</answerD>
<correct>A</correct>
</problem>
</test>
```

This code is a little more typical of most XML data because it has multiple levels of encoding. The entire document can be seen as an array of problem nodes, and each problem node can be viewed as a set of answers and the correct answer. The simpleXML API can handle these more complex documents with ease, as shown in the quizReader.php program displayed in Figure 8.6.

![](img/0491b556bd59d854a92ff3f00714cc3a_342_0.png)

When the XML code is a little more complex, you may need to carefully examine the raw XML code to best interpret it. Once I recognized that the document is essentially an array of problems, the XML interpretation became relatively easy.

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Quiz Reader</title>
<style type = "text/css">
li {
	list-style-type: upper-alpha;
}
</style>
</head>
<body>
<?php
//quiz reader
//demonstrates working with more complex XML files

//load up a quiz file
$xml = simplexml_load_file("python.xml");

//step through quiz as associative array
foreach ($xml->children() as $problem){
    //print each question as an ordered list.
    print <<<HERE
    <h3>$problem->question</h3>
    <ol>
    <li>$problem->answerA</li>
    <li>$problem->answerB</li>
    <li>$problem->answerC</li>
    <li>$problem->answerD</li>
    </ol>
    HERE;
} // end foreach

//directly accessing a node:
print "<p> \n";
print $xml->problem[0]->question;
print "</p> \n";
?>
</body>
</html>
```

This procedure can be done in a number of steps:

- 1. Load the quiz as XML data.
- 2. Use a foreach loop to examine each element of the xml's children() array as an individual problem. In this example, the $problem variable doesn't contain simple string data, but another node with its own elements.
- 3. Inside the loop, use tag references to indicate the elements of the problem you want to display. (Note that I chose not to display each question's answer, but I could have if I wanted.)

If you want to display a particular element's value, do so using array-style syntax. This line refers to problem number 0:

```
print $xml->problem[0]->question;
```

It then looks for a subelement of a problem called question and displays that value. If you are working with an extremely complicated XML document, you can use structures like this to map directly to a particular element. Essentially, the simpleXML system lets you think of an XML document as a set of nested arrays. This allows you access to a potentially complex document in whatever detail you want.

## IN THE REAL WORLD

You might want to use XML data in these main instances:

- You want a better organizational scheme for your information but don't want to deal with a formal database system. In this case, you can create your own XML language and build programs that work with the data. This is the use of XML described in this chapter.
- You have XML data formatted in a predefined XML structure that you want to manipulate. There are XML standards published for describing everything from virtual reality scenes and molecular models to multimedia slideshows. You can use the features of simpleXML (or one of PHP's other XML parsers) to manipulate this existing data and create your own program for interpreting it. Of course, HTML is rapidly becoming a subset of XML (in fact, the XHTML standard is simply HTML following stricter XML standards), so you can use XML tricks to load and manage an XHTML file. This might be useful for extracting a web page's links or examining a web page's images.
- You need a stand-in for relational data. Most database management systems allow you to import and export data in XML format. XML can be a terrific way to send complex data, such as database query results or complete data tables, to remote programs. Often programmers write client-side code in a language such as JavaScript or Flash and use a server-side program to send query results to the client as XML data.

## RETURNING TO XCMS

With all this XML knowledge, you're ready to refit the CMS introduced earlier in this chapter with an XML structure. My basic plan for the XCMS is to allow more parameters for each page. The original CMS (without XML) allows two parameters. The parameters are added directly to URLs with the post method. This quickly becomes unwieldy. By switching to an XML format, I can place all the parameters necessary for displaying a page into an XML document, then have my CMS program extract that data from the document.

## Extracting Data from the XML File

The XCMS program relies on repeated calls to the same program to generate the page data. The XCMS program is much like simpleCMS except–rather than pulling parameters directly from the URL–XCMS takes an XML filename as its single parameter and extracts all the necessary information from that file.

```
<?php

//XCMS
//XML-Based Simple CMS system
//Andy Harris for PHP/MySQL Adv. Beg 2nd Ed.
//NOTE: Requires simpleXML extensions in PHP 5.0!

//get an XML file or load a default
if (filter_has_var(INPUT_GET, "theXML")){
    $theXML = filter_input(INPUT_GET, "theXML");
} else {
    $theXML = "main.xml";
} //end if

//Open up XML file
$xml = simplexml_load_file($theXML);

if ( !$xml){
    print ("there was a problem opening the XML");
} else {

//include ($xml->css);
include($xml->top);

print "<div class = \"menuPanel\">\n";
include ($xml->menu);
print "</div>\n";
```
