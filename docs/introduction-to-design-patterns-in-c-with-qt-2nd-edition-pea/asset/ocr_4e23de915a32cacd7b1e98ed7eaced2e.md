```
}
if (name == "li") {
    QDomNode parent = element.parentNode();
    QDomElement liatism = createElement("listitem");
    parent.replaceChild(liatism, element);
    element.setTagName("para");
    liatism.appendChild(element);
    return liatism;
}
[ . . . ]
```

+   1 Modifying attributes—any c becomes condition=
+   2 This transformation is more interesting because we replace <li> text </li> with <listitem><para> text </para></listitem>.
+   3 Remove the <li> tag: put a listitem in its place.
+   4 Modify tag name in-place.

When run, this example pops up a window like Figure 15.5, with two tree views shown side-by-side, letting us inspect the XML documents before and after the transformation.

![](bbox=[0.16, 0.54, 0.84, 0.83])

# FIGURE 15.5 XML Tree Views