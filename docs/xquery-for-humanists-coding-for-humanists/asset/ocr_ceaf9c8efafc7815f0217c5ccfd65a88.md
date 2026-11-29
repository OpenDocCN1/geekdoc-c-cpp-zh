+   b. The `typeswitch` expression begins operating on `$originals`.
+   c. The typeswitch's 1st `case` clause, `text()` does not match the TEI `<div>` element.
+   d. The typeswitch's 2nd `case` clause, `element(tei:div)`, does match it. (So no further case clauses are tested.)
+   e. The matching 2nd `case` clause proceeds, creating a new HTML `<div>` element.
+   f. Inside this new element, we take the 3 direct child nodes of the TEI `<div>` (the TEI `<p>` element, the `comment` node, and the TEI `<blockquote>` element), and pass them to the `local:transform()` function—the first recursive call of this function.

+   2. The `local:transform()` function receives these 3 child nodes as its new `$originals` argument.
+   a. The FLWOR iterates over the 3 nodes in the new `$originals` argument, passing each of them in turn to the `typeswitch` expression.
+   b. The first node, the TEI `<p>` element, is handled by the 3rd case clause, `element(tei:p)`. This element is transformed into an HTML `<p>` element, whose only child node, the text of the paragraph, is passed to the `local:transform()` function again (the 2nd recursive call), which is handled by the 1st `case` clause, `text()`, and is returned intact, without any change, as the contents of the new HTML `<p>` element.
+   c. The second node, the `comment` node, matches none of the case clauses, so it falls back on the default case, and is returned intact.
+   d. The third node, the TEI `<blockquote>` element, is handled by the 4th case clause, `element(tei:quote)`, which returns an HTML `<blockquote>` element, whose only child node, the TEI `<lg>` element, is passed to the `local:transform()` function again (the 3rd recursive call). This TEI `<lg>` element is turned into an HTML element, whose two child `<li>` elements are passed to the `local:transform()` function (the 4th recursive call).

+   3. The `local:transform()` function receives the two TEI `<li>` elements.
+   a. Both TEI `<li>` elements are run through the FLWOR clause and handled by the 6th `case` clause, `element(tei:li)`.
+   b. Unlike the other element cases, this case does not simply