The first three lines are a special type of parameter entity declaration. This declaration is different from the ones we have seen previously in that its value is not a string but instead consists of a formal public identifier followed by a system identifier, much as would be found in a DOCTYPE tag. The system identifier in this case is a relative rather than absolute URL, and is considered to be relative to the URL of the document containing the entity declaration. So, if the system identifier in the DOCTYPE is as shown earlier, then the absolute URL corresponding to the relative HTMLlat1 system identifier would be http://www.w3.org/TR/xhtml1/DTD/xhtml1-lat1.ent. If you visit this file, you will see a long list of entity declarations such as

```
<!ENTITY nbsp "&#160;"<!--- no-break space,
U+00A0 ISonum -->
```

A parameter entity such as HTML.lat1 that is associated with a file is known as an _external entity_, and the file it includes—which must contain only entity declarations, not declarations for elements or attribute lists—is known as an _entity set_.

Notice that the declaration of the HTML.lat1 entity is followed by a reference to the entity (%HTML.lat1;). This reference is needed because the entity declaration itself simply associates a name (HTML.lat1 in this case) with a file. The entity reference then causes the file to be imported into the DTD.

Finally, although you can find the XHTML 1.0 Strict DTD at the URL given and from there locate the entity sets that it includes, for human consumption I recommend viewing the marked-up DTD versions found at [W3C:XHTML-DTDs].

We now turn to the last topic in this chapter: how are HTML documents created in practice?

# ## 2.11 Creating HTML Documents

HTML documents can be created in a number of ways. One way is to open a simple text editor, such as Notepad in Microsoft Windows, and simply type in the markup and content of the document. However, this approach is seldom used in practice. A slightly more automated approach is to use an editor such as Emacs that can be customized to provide certain HTML/XML-specific features, such as tag highlighting, “smart” tabbing, automated generation of closing tags, and much more.

Higher-level tools that generate HTML from user input while for the most part hiding the underlying HTML syntax are also available. For example, most current word processors, such as Microsoft Word, allow you to save a document in HTML format (in Word, this may be accomplished by selecting the Web Page file type in the Save As window). So you can create a document using familiar word-processing features and have the word processor automatically convert the text formatting and other markup-type operations you applied to the document into an equivalent HTML document. This approach has the disadvantage that you do not have direct access to (or even much control over) the generated HTML.

Alternatively, several applications are available that provide word-processing-type functionality but also closely integrate access to an HTML representation of the document. For instance, the full Mozilla 1.4 package includes a Composer feature under the Window