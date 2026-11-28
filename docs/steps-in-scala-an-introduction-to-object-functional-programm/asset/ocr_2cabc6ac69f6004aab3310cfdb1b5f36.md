```
<poet realname="yes"> Yannis Papadopoulos </poet>
<stanza>
<verse> There's magic everywhere </verse>
</stanza>
</poem>
println(poem)
```

Here we have started the XML content on a separate line purely for aesthetic reasons. The XML content is not stored as a long string, but as an instance of class scala.xml.Elem. The definition of this class is roughly as follows:

```
class Elem(val prefix: String,
 val label: String,
 val attributes: MetaData,
 val scope: NamespaceBinding,
 val child: Node*) extends Node { . . . }
```

Here prefix is a namespace prefix which may be null, but not an empty string; label is the element name; attributes is a linked list of attributes (see Exercise 3.3 on page 99); scope is the scope containing the namespace bindings; and child is the children of this node. Class MetaData holds an attribute (i.e., both the name of an attribute and its value) and a linked list of attributes. Every instance of class MetaData is either an instance of

```
UnprefixedAttribute(key,value,Null)
```

or an instance of

```
PrefixedAttribute(namespace_prefix,key,value,Null)
```

or just Null, that is, the empty attribute list. Having explained the use of the fields of class Elem, it would be interesting to see how one can encode XML content as an Elem object. The code snippet that follows shows how the XML content representing a poem can be represented as an Elem object:

```
import scala.xml._
var poem2 =
 Elem(null, "poem", Null, TopScope,
 Elem(null, "title", Null, TopScope,
 Text("Magic Everywhere")),
 Elem(null, "poet",
 new UnprefixedAttribute("realname","yes", Null),
 TopScope, Text("Yannis Papadopoulos")),
 Elem(null, "stanza", Null, TopScope,
 Elem(null, "verse", Null, TopScope,
```