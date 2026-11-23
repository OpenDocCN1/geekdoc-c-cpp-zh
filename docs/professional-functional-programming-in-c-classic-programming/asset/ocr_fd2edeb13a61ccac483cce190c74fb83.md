```
```
<group>
<label>Name</label>
</edit />
</group>
<group>
<label>Password</label>
</edit />
</group>
<group>
<checkbox>Remember me</checkbox>
</group>
<group>
<button>OK</button>
<button>Cancel</button>
</group>
</form>
```
```

This is a representation of a piece of UI — a form with a few UI elements, grouped together using group elements. The complete code represents a login dialog. The important point is in the structure: the groups can contain other elements, and they are elements themselves, so they can be contained inside other groups. This is an example of data that can be stored in recursive data structures. Here are a few classes that represent a structure like that in the XML code:

```
```
public class Element { }
public class ContentElement : Element {
public string Content { get; set; }
}
public class Group : Element {
public List<Element> Elements { get; set; }
}
public class Form : Group { }
public class Label : ContentElement { }
public class Checkbox : ContentElement { }
public class Button : ContentElement { }
public class Edit : ContentElement { }
```
```

The recursion happens in the Group class, which has a collection of Elements, which can in turn be groups. The code to read the XML from a file and parse it into a class instance hierarchy to represent the content is this:

```
```
static void ReadUI() {
XmlDocument doc = new XmlDocument();
doc.Load("ui.xml");
var elementTree = BuildElementTree(doc.DocumentElement);
}

static Element BuildElementTree(XmlNode xmlNode) {
switch (xmlNode.Name) {
case "form":
return BuildForm(xmlNode);
case "group":
return BuildGroup(xmlNode);
case "label":
```
```