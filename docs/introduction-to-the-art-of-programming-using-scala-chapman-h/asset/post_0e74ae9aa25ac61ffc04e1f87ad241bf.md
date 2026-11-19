
<quizzes>85</quizzes>
<tests>67</tests>
<assignments>20</assignments>
</student>
</course>

Here all the grades of the same type have been given as contents of elements with the proper names. This makes things much shorter and does not significantly increase the difficulty of parsing the grades. It does remove the flexibility of attaching additional information with each grade such as the comments.

There is not a rule that tells you if information should be stored in separate tags, as attributes in tags, or as text inside of elements. For specific applications there will be certain standards. XHTML is a perfect example of that. For your own data, it will be up to you as a developer or your team to determine how you want to encode the information. Whatever is decided, you need to hold to it consistently.

## 14.2 XML in Scala

XML is not part of the normal first semester topics in Computer Science, but Scala makes it so easy that there is no reason not to. To see this, simply go to the REPL and type in valid XML.

```
scala> <tag>Some XML.</tag>
res0: scala.xml.Elem = <tag>Some XML.</tag>
```

The Scala language has a built in XML parser that allows you to write XML directly into your code. You can see that the type of this expression is scala.xml.Elem.

The scala.xml package contains the types related to XML. We will run through some of the more significant here.

- Elem - Represents a single element. This is a subtype of Node.
- Node - Represents a more general node in the XML document. This is a subtype of NodeSeq.
- NodeSeq - Represents a sequence of Nodes.
- XML - A helper object that has methods for reading and writing XML files.

There are quite a few other types that you can see in the API, but we will focus on these as they give us the functionality that we need for our purposes.

### 14.2.1 Loading XML

The XML object has methods to either read from files or write to files. The loadFile method can be used to read in a file. If the first example XML that was shown is put in a file with the name 'grades.xml', then the following call would load it in.

```
scala> xml.XML.loadFile("grades.xml")
res4: scala.xml.Elem =
<course name="CSCI 1320">
<student lname="Hughes" fname="Jason">
    <quiz grade="98">...</quiz>
    <quiz grade="100">...</quiz>
    <quiz grade="90">...</quiz>
    <test grade="94">...</test>
    <assignment grade="100">...</assignment>
    Code compiled and runs fine.
    </assignment>
    </student>
    <student lname="Peese" fname="Kevin">
    <quiz grade="85">...</quiz>
    <quiz grade="78">...</quiz>
    <test grade="67">...</test>
    <assignment grade="20">...</assignment>
    Code did not compile.
    </assignment>
    </student>
    </course>
```

Clearly this is the contents of the XML file that we had created. All that is missing is the comment, which was there for human purposes, not for other programs to worry about. In addition, the empty tags have also been converted to start and end tags with nothing in between. This illustrates that the empty tags were also just for human convenience and their meaning is the same as an empty pair of start and end tags.

### 14.2.2 Parsing XML

Once we have this Elem object stored in res4, the question becomes how you get the information out of it. The NodeSeq type, and hence the Node and Elem types which are subtypes of it, declare operators \\ and \\\\. These operators are used to search inside the contents of an object. Both operators take a second argument of a String that gives the name of what you want to look for. The difference is how far they search. The \\ operator looks only for things at the top level, either Nodes in the current sequence if we have a true NodeSeq, or children of this node if we have a Node or Elem. The \\\\, on the other hand, finds anything that matches at any depth below the current level. To illustrate this, we will do three example searches.

```
scala> res4 \\ "student"
res5: scala.xml.NodeSeq =
NodeSeq(<student lname="Hughes" fname="Jason">
    <quiz grade="98">...</quiz>
    <quiz grade="100">...</quiz>
    <quiz grade="90">...</quiz>
    <test grade="94">...</test>
    <assignment grade="100">...</assignment>
    Code compiled and runs fine.
    </assignment>
    </student>,
    <student lname="Peese" fname="Kevin">
    <quiz grade="85">...</quiz>
    <quiz grade="78">...</quiz>
    <test grade="67">...</test>
    <assignment grade="20">...</assignment>
    Code did not compile.
    </assignment>
    </student>
)
```

```
scala> res4 \\ "test"
res6: scala.xml.NodeSeq = NodeSeq()

scala> res4 \\\\ "test"
res7: scala.xml.NodeSeq = <test grade="94"></test>, <test grade="67"></test>
```

The first two searches use the \\ operator. The first one searches for elements that have the tag name "student". It finds two of them because they are at the top level and gives back a NodeSeq with them in it. The second search looks for tags that have the name "test". This search returns an empty NodeSeq. This is because while there are tags with the name "test" in res4, they are nested more deeply inside of the "student" elements as such, are not found by the \\ operator. The last example searches for the same tag name, but does so with \\\\, which searches more deeply, and hence gives back a NodeSeq with two Nodes inside of it.

The \\ and \\\\ operators can also be used to get the attributes from elements. To get an attribute instead of a tag, simply put a "@" at the beginning of the string you are searching for. Here are three searches to illustrate this.

```
scala> res4 \\ "@name"
res8: scala.xml.NodeSeq = CSCI 1320

scala> res4 \\ "@grade"
res9: scala.xml.NodeSeq = NodeSeq()

scala> res4 \\\\ "@grade"
res10: scala.xml.NodeSeq = NodeSeq(98, 100, 90, 94, 100, 85, 78, 67, 20)
```

The first search uses \\ to get the name of the top level node. Using \\ to look for a @grade at the top level node does not give us anything, but using \\\\ will return the values of all the @grades in the document.

Of course, what you really want to do is put the information from this XML file into a structure that can be used in the program. Given what we have learned, this would mean that we want to put things into case classes. The data in this XML file corresponds very closely to the student type that was created in chapter 10. That case class looked like this.

```
case class Student(name:String,assignments:List[Double],tests:List[Double],
quizzes:List[Double])
```

In that chapter we parsed a flat file into an Array of Students. Now we will demonstrate how to do the same thing using the XML. We will start with a function that takes a Node that should be a Student element and returns a Student object. Such a function might look like the following.

```
def studentFromXML(elem: xml.Node): Student =
Student((elem \\ "@fname") + " " + (elem \\ "@lname"),
(elem \\ "assignment").map(n =>
(n \\ "@grade").toString.toDouble).toList,
(elem \\ "test").map(n => (n \\ "@grade").text.toDouble).toList,
(elem \ "quiz").map(n => (n \ "@grade").text.toDouble).toList
```

This function builds a Student object and passes in the four required arguments. The first is the name, which is made from the fname and lname attributes of the element. After that are three Lists of grades for the assignments, tests, and quizzes, respectively. These all have a similar form. They start by doing a search for the proper tag name and mapping the result to a function that converts the value of the grade attribute to a Double. The call to text is required because the result of \ here is a Node, not a String, and the Node type does not have a toDouble method. The last part of each grade type is a call to toList. This is required because the map is working on a NodeSeq and will give back a Seq, but a List is required for the Student type.

The use of map probably does not jump out to you at first. Hopefully at this point you have become quite comfortable with it and other higher-order methods. However, if you think a bit you will realize that is a bit surprising here because the thing it is being called on is not a List or an Array. Instead, it is a NodeSeq. This works because the NodeSeq is itself a subtype of Seq[Node], meaning that all the methods we have been using on other sequences work just fine on this as well.

This is useful for getting our array of students as well. The following line shows how we can use map and toArray to get the result that we want with the studentFromXML function.

```
scala> (res4 \ "student").map(studentFromXML).toArray
res15: Array[Student] = Array(Student(Jason Hughes,List(100.0),List(94.0),List(98.0, 100.0, 90.0)), Student(Kevin Peese,List(20.0),List(67.0),List(85.0, 78.0)))
```

Again, the call to toArray gives us back the desired Array[Student] instead of a more general Seq[Student].

The text method applied to a full Elem will give you all of the text that appears inside of it and all subelements. So calling text on res4 gives the two comments along with a lot of whitespace. To get just the comment on any particular grade, you would parse down to that specific element and call the text method on it.

### 14.2.3 Building XML

So now you know how to get the contents of an XML file into a useful form in Scala. What about going the other way? Assume that the code we just wrote were used in the meme-based application from chapter 10 and that changes were made and now we want to write the results back out to a file. The first step in this would be to build the Node that represents the data.

We saw above that we can put XML directly into a Scala program or the REPL and it will be parsed and understood. However, that alone does not give us the ability to put values from the program back into the XML file. Fortunately, this is not hard to do either. Inside of XML that is embedded in a Scala program you can embed Scala expressions inside of curly braces. We will start with a simple example.

```
scala> <tag>{4+5}</tag>
res19: scala.xml.Elem = <tag>9</tag>
```

Here the expression 4+5 has been put in curly braces and as you can see it evaluates to the value 9 as it should. The code you put inside of the curly braces can be far more complex and built additional XML content or tags.

We will use this to write a function that packs a Student object into an XML node.

This code looks like the following.
