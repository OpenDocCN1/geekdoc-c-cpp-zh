```
typeswitch ($originals)
case text() return
$originals
case element(tei:div) return
<div> { local:transform($originals/node()) } </div>
case element(tei:p) return
<p> { local:transform($originals/node()) } </p>
case element(tei:quote) return
<blockquote>
{ local:transform($originals/node()) }
</blockquote>
case element(tei:lg) return
<p> { local:transform($originals/node()) } </p>
case element(tei:l) return
(
local:transform($originals/node()),
if ($originals/following-sibling::tei:l) then
<br/>
else ()
)
default return
$originals
);
```

This function takes a single argument, `$originals`, which we define liberally as containing one or more XML nodes. It contains rules for what to do to `$originals` depending on its identity: a text node, one of five different TEI elements, or other.

Imagine that we had defined a variable, `$doc`, with the value of our sample TEI document, the `<div>` element above. We would transform our TEI by calling `local:transform($doc)`. Let's examine what happens to our TEI when the function begins working on it:

+   1. The `local:transform()` function receives the TEI `<div>` element as its `$originals` argument.
+   
+   a. The FLOWR only runs once, since `$originals` consists of a single node.