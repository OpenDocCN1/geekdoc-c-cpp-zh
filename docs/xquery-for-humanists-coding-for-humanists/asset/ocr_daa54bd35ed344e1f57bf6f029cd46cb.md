We'd like to add a rating to the elements in this record. How do we insert a `<rating>` element? We cannot just slip in that information. Instead, we build a duplicate element by copying all sub-elements of `<movie>` and adding a `<rating>` element.

```
xquery version "3.1";

let $movie :=
<movie>
  <title>The Piano</title>
  <director>Jane Campion</director>
  <date>1993</date>
</movie>

let $Rating := element rating { "R" }
return element movie { $movie/*, $Rating }
```

Here, we copy all the child elements of the original `<movie>` element (bound to the $movie variable) by using a wildcard with our path expression: $movie/*. We then add an additional element contained in the $Rating variable. We wrap these two items in a newly constructed `<movie>` element. The result:

```
<movie>
  <title>The Piano</title>
  <director>Jane Campion</director>
  <date>1993</date>
  <rating>R</rating>
</movie>
```

We can use a similar method to remove information. If we want to reproduce the record without the date, we can use the same expression as above but change the return clause to read:

```
element movie { $movie/* except $movie/date }
```