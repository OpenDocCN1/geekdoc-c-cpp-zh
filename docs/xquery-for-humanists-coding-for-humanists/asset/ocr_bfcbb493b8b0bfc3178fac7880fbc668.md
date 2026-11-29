+   - = equal
+   - != not equal
+   - < less than
+   - <= less than or equal
+   - > greater than
+   - >= greater than or equal

The main thing is not to confuse value comparisons with general comparisons. Value comparisons compare atomic values, that is, an individual value, such as a number or string, with another individual value, such as another number or string. General comparisons allow you to ask questions like whether or not a number or string appears in a sequence of numbers or strings. It’s easy to get these questions mixed up, especially since you can always use general comparisons when you probably should be writing value comparisons. But if you get them mixed up, you could receive surprising results from your expressions when your data grows in complexity. For instance, you might discover that while `1 eq 1` evaluates to true and `1 eq (1, 2)` returns an error, `1 = (1, 2)` evaluates to true.

By the way, there’s still one more kind of comparison in XQuery and XPath: node comparisons. A node comparison asks whether an XML node is the same or different from another XML node. All nodes have an implicit identity that distinguishes them from other nodes, even when those other nodes have the same content. You can ask whether two nodes have the same identity with the `is` operator. The query below illustrates how to make identity comparisons.

```
xquery version "3.1";

let $title := <title>se questo è un uomo</title>
let $titolo := <title>se questo è un uomo</title>
let $titel := $title
return $title is $titolo
```