of tags that are either syntactic (HTML) and give indications as to how the file should be represented, or semantic (XML).

Here is a small piece from an XML file:

```
<book>
<chapter>
<name>Introduction</name>
<length>25 pages</length>
<description>
Motivations about the book
</description>
<exercises>0</exercises>
</chapter>
<chapter>
<name>The Data</name>
<length>18 pages</length>
<description>
Describe some cases where the data is made of strings
</description>
<exercises>0</exercises>
</chapter>
<chapter>
<name>Strings and Languages</name>
<length>35 pages</length>
<description>
Definition of strings and stringology
</description>
<exercises>23</exercises>
</chapter>
</book>
```

Between the many problems when working with these files, one can aim to find the grammar corresponding to a set of XML files.

One very nice application in which grammatical inference has been helpful is that of building a wrapper automatically (or semi-automatically). A wrapper is supposed to take a web page and extract from it the information for which it has been designed. For instance, if we need to build a mailing list, the wrapper would find in a web page the information that is needed. Obviously, the wrapper will work on the code of the web page: the HTML or XML file. Therefore, grammatical inference of tree automata is an obvious candidate.

Another feature of the task is that labelling the examples is cumbersome and can be noisy. The proposal is to do this on the fly, through an interaction between the system and the user. This will justify in part the rising interest in active learning methods.