
## Chapter 14

## XML

- 14.1 Description of XML ........................ 350
- 14.1.1 Tags .................................... 350
- 14.1.2 Elements ................................ 350
- 14.1.3 Attributes .............................. 351
- 14.1.4 Content ................................. 351
- 14.1.5 Special Characters ...................... 351
- 14.1.6 Comments ................................ 351
- 14.1.7 Overall Format .......................... 352
- 14.1.8 Comparison to Flat File ................. 352
  - 14.1.8.1 Flexibility in XML .................. 352
- 14.2 XML in Scala .............................. 353
- 14.2.1 Loading XML ............................. 353
- 14.2.2 Parsing XML ............................. 354
- 14.2.3 Building XML ............................ 356
- 14.2.4 Writing XML to File ..................... 357
- 14.2.5 XML Patterns ............................ 358
- 14.3 Putting it Together ....................... 358
- 14.4 End of Chapter Material ................... 364
- 14.4.1 Summary of Concepts ..................... 364
- 14.4.2 Self-Directed Study ..................... 365
- 14.4.3 Exercises ............................... 365
- 14.4.4 Projects ................................ 366

This chapter deals with XML, short for eXtensible Markup Language. XML is technically a completely language-independent topic. Scala was developed with XML in mind and makes it easy to work with.

In chapter 9, we learned how to read “from” and “write to” text files. The files that we used in that and the following chapters are what are called “flat” text files. They have the data in them with nothing that tells us about the nature of the data other than formatting. The advantages of this is that it is fairly simple to read and write and it can be both read and written with standard tools like a text editor. The disadvantages are that it can be slow and it lacks any inherent meaning so it is hard to move the information from one program to another. It is also somewhat error prone because so much information is in the formatting. XML addresses the latter disadvantage, without losing the advantages.

The eXtensible Markup Language is a standard for formatting text files to encode any type of information. It is a markup language, not a programming language. The standard simply defines a format for encoding information in a structured way. It is likely that you have heard of a different markup language called HTML, the HyperText Markup Language. HTML is used to encode web pages and has a format very similar to XML. Indeed, a newer standard called XHTML is basically HTML that conforms to the XML rules.

### 14.1 Description of XML

Everything in an XML file can be classified as either markup or content. Markup in XML is found between '<' and '>' or between '&' and ';'. The content is anything that is not markup. To help you understand XML we will look at an example XML file. This example is built on the idea of calculating grades for a course.

```
<course name="CSCI 1320">
<student fname="Jason" lname="Hughes">
    <quiz grade="98"/>
    <quiz grade="100"/>
    <quiz grade="90"/>
    <test grade="94"/>
    <assignment grade="100">
    <!-- Feedback -->
    Code compiled and runs fine.
    </assignment>
</student>
<student fname="Kevin" lname="Peese">
    <quiz grade="85"/>
    <quiz grade="78"/>
    <test grade="67"/>
    <assignment grade="20">
    Comment didn't compile.
    </assignment>
</student>
</course>
```

Just reading this should tell you what information it contains. Now we want to go through the different pieces of XML to see how this was built.

#### 14.1.1 Tags

Text between '<' and '>' characters are called TAGS. Nearly everything in our sample XML file is inside of a tag. The first word in the tag is the name of the tag and it is the only thing that is required in the tag. There are three types of tags that can appear in an XML file.

- Start tag - Begins with '<' and ends with '>',
- End tag - Begins with '</' and ends with '>',
- Empty-element tag - Begins with '<' and ends with '/>'.

Tags can also include attributes, which come after the name and before the close of the tag. These are discussed below.

#### 14.1.2 Elements

The tags are used to define ELEMENTS which give structure to the XML document. An element is either a start tag and an end tag with everything in between or else it is an empty element tag. The empty element tag is simply a shorter version of a start tag followed by an end tag with nothing in between.

Elements can be nested inside one another. In our sample file, there is a course element that encloses everything else. There are two student elements inside that. Each of these includes elements for the different grades. Most of these are empty elements, but the assignments are not empty and have contents in them.

Any time there is a start tag, there should be a matching end tag. When elements are nested, they have to be nested properly. That is to say that if element-2 begins inside of element-1, then element-2 must also end before the end of element-1. In addition to other elements, you can place general text inside of elements.

#### 14.1.3 Attributes

Additional information can be attached to both start tags and empty element tags in the form of ATTRIBUTES. An attribute is a name value pair where the value is in quotes and the two are separated by an equal sign. The example XML is loaded with attributes. In fact, every start or empty element tag in the example has an attribute. It is not required that these tags have an attribute, but it is a good way to associate simple data with a tag. Some of the tags in the example show that you can also have multiple attributes associated with them.

#### 14.1.4 Content

Between a start tag and an end tag you can not only put other tags, you can put plain text. This text is the contents of the element. In the example XML, the assignment element has text in it that serves as a comment on the grade. The text that you put inside of an element is unformatted and can include anything you want. Unlike the markup part of the XML document, there is no special formatting on content.

#### 14.1.5 Special Characters

While the content does not have any special formatting, it is still embedded in an XML document. There are certain characters that are special in XML that you can not include directly in the content. For example, if you put a '<' in the content it will be interpreted as the beginning of a tag. For this reason, there is a special syntax that you can use to include symbols in the content of an XML file. This syntax uses the other form of markup that begins with `&` and ends with `;`. There are five standard values defined for XML.

- `&amp;` = `&`
- `&apos;` = `'`
- `&gt;` = `>`
- `&lt;` = `<`
- `&quot;` = `"`

There are many more defined for other specific markup languages. If you have ever looked at HTML you have probably seen `&nbsp;` used to represent spaces.

#### 14.1.6 Comments

Just like with code, it is helpful to occasionally put comments in your XML. A comment begins with `'<!--'` and ends with `'-->'. You can put whatever text you want between these as long as it does not include the sequence to end the comment.

#### 14.1.7 Overall Format

There are two rules that are significant for XML. First, the entire XML document must be inside of a single element. In the example above everything was in the course element. Had we wanted to have more than one course element, we would have had to create some higher-level element to hold them.

In addition, most XML files will begin with an XML declaration that comes right before the element containing the information. The declaration has a slightly different syntax and might look like the following line.

```
<?xml version="1.0" encoding="UTF-8" ?>
```

#### 14.1.8 Comparison to Flat File

To better understand the benefit of XML, we will compare our XML file to a flat file that might be used to store basically the same information. Here is a flat file representation of the grade information from the XML above.

```
CSCI 1320
2
Jason Hughes
98 100 90
90
100
Kevin Peese
85 78
67
20
```

This is a lot shorter, but unless you happen to know what it is encoding, you can not figure much out about it. Namely, the numbers in the file are hard to distinguish. The 2 near the top you might be able to figure out, but without additional information, it is impossible to determine which lines of grades are assignments, quizzes, or tests.

The flat file also lacks some of the information that was in the XML. In particular, comments on the assignments in the XML format are missing in this file. It would be possible to make the flat file contain such information, but doing so would cause the code required to parse the flat file to be much more complex.

##### 14.1.8.1 Flexibility in XML

A significant “Catch 22” of XML is that there are lots of different ways to express the same information. For example, the comment could have been given as an attribute with the name comment instead of as contents of the element. Similarly, if you do not want to allow comments, you could shorten the XML to be more like the flat file by changing it to the following format.

```
<course name="CSCI 1320">
<student fname="Jason" lname="Hughes">
<quizzes>98 100 90</quizzes>
<tests>94</tests>
<assignments>100</assignments>
</student>
<student fname="Kevin" lname="Peese">
```
