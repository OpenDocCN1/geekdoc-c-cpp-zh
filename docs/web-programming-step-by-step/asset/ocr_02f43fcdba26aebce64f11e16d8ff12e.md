# Common Error

Improper nested list placement

![](bbox=[0.21, 0.05, 0.28, 0.09])

When nesting a list inside another list, the sub-list must be defined after the parent list item's opening tag and be closed before the parent item's closing tag. Two common errors in list nesting are closing the parent list's item element too early, and forgetting to close the enclosing list item completely. Both of these errors are demonstrated in order in the Example 2.23.

```
<ul>
<li>Simpsons:</li>
<ul>
<li>Bart</li>
<li>Lisa</li>
</ul>
</li>
<li>Family Guy:</li>
<ul>
<li>Peter</li>
<li>Lois</li>
</ul>
</li>
</ul>
```

# Example 2.23 Common error: Improper nested list placement

Although some browsers are still able to display these lists correctly, it is still invalid HTML. The fact that a ul cannot directly contain another ul is one illustration of the fact that not every element is allowed to contain every other element. The References section at the end of this chapter links to a page with a complete list of which elements are allowed to contain which.

# Definition lists (dl, dt, dd)

| Element | dl | dt | dd |
|---|---|---|---|
| Description | Definition list (block) | Term (block) | Description/definition (block) |
| Syntax | <dl>
<dt>content</dt>
<dd>content</dd>
...
<dt>content</dt>
<dd>content</dd>
</dl> | <dt>content</dt> | <dd>content</dd> |

A definition list is one where each item has two parts: a name and a value associated with that name. Definition lists are good for representing items where two pieces of information are closely related to each other, such as a list of vocabulary words and their definitions, a list of topics and descriptions of those topics, or a list of people's names and phone numbers. If you're familiar with the concept of a map (sometimes called a dictionary, hash table, or associative array) in programming, a definition list is analogous to a map where the keys are the terms and the values are the definitions.

The overall definition list is represented by the dl element. A name is designated by the dt element (short for "definition term"), and a value is designated by the dd element (short for "definition description"). All three are block-level elements. Example 2.24 shows a definition list and its resulting appearance in the browser.