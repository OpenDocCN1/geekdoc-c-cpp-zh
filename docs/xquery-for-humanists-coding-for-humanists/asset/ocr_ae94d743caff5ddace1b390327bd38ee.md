```
let $books := $list/book
for $book in $books
order by $book/@date, $book/text()
return $book
```

By combining primary and secondary sort orders, we produce a very respectable list of <book> elements.

```
<book date="2013">Emergence of the Digital Humanities</book>
<book date="2013">Hacking the Academy</book>
<book date="2013">Macroanalysis</book>
<book date="2014">Digital Critical Editions</book>
<book date="2015">Digital Humanities</book>
<book date="2015">Interdisciplining Digital Humanities</book>
<book date="2016">New Companion to Digital Humanities</book>
```

We've now covered all the clauses of the FLWOR expression—for, let, where, order by, and return. So we should be finished with our coverage of FLWOR expressions, right? Well, not quite. Recent versions of XQuery have added additional clauses to the FLWOR expression: count, group by, and window. While these clauses have not made it into the acronym, they might prove very useful. We'll cover count and group by in this chapter. The window clause is a little more complicated, so we'll defer that technique to chapter seven.

# 5.3.5 Counting Results

It's useful sometimes to count the items in your FLWOR expressions. For instance, you might want to number the items in a list. There are two ways you can accomplish this task.

The first is to use a positional variable in your for clause. Drawing on our list of books, you could rewrite our initial FLWOR expression to iterate through the list of books like this.