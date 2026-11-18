With these numeric pseudo-classes, you can pinpoint which elements you want to target without adding classes to the markup. The most common example is a table where every other row is a slightly darker color to make it easier to read. We used to have to add odd or even classes to every tr to accomplish this. Now, we can simply declare tr:nth-of-type(odd) to target every odd line without touching the markup. You can even take it a step further with three-colored striped tables: target tr:nth-of-type(3n), tr:nth-of-type(3n+1), and tr:nth-of-type(3n+2) and apply a different color to each.

+   - **E:first-child** The element E if E is the first child of its parent. This is the same as E:nth-child(1).
+   - **E:last-child** The element E if E is the last child of its parent, same as E:nth-last-child(1).
+   - **E:first-of-type** The same as :nth-of-type(1).
+   - **E:last-of-type** The same as :nth-last-of-type(1).
+   - **E:only-child** Element E if E is the only child of its parent.
+   - **E:only-of-type** Element E if E is the only element of type E that is a direct child of its parent element.

![](bbox=[0.41, 0.705, 0.46, 0.75])

# Child versus Type

In employing the structural selectors of nth-of-type and nth-child, it’s important to understand what “child” and “type” mean in this case. “Child” looks at all the child elements that match the count and check if the precursor is a match. “Type” looks at all the elements that match the precursor first, then matches based on the count.