```
<director>Bruce Lee (1940-1973)</director>
<date>1972</date>
</movie>
```

Another significant difference between the two variants of the replace clause is that, when used apart from a transform expression, replace value of preserves the node identity whereas the simple replace clause does not. We'll cover that difference in more detail below.

# 9.2.4 Rename

Rounding off our exploration of updating expressions, we come finally to rename. As the name indicates, rename changes the name of an element or attribute. The syntax reads: rename node $mutated as $string. To change the name of our <movie> element to film, we'd write this expression:

```
xquery version "3.1";

let $Movie :=
<movie>
<title>Way of the Dragon</title>
<director>Bruce Lee</director>
<date>1972</date>
</movie>

return
copy $mutated-movie := $movie
modify rename node $mutated-movie as "film"
return $mutated-movie
```

The result comes back as:

```
<film>
<title>Way of the Dragon</title>
<director>Bruce Lee</director>
<date>1972</date>
</film>
```