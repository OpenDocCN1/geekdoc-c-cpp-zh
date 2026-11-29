To look up the Chinese title with the lookup operator, we can use the expression

```
$article?titles?chinese.
```

What happens if you don't know the structure of the map, but you want to find the value of a particular key? With maps, there is no equivalent of the XPath descendant-or-self axis to return all entries of a given name wherever they appear in a map's hierarchy; the map lookup operator limits you to descending each level of the hierarchy: `?titles?chinese`. However, there is a function called `map:find()` that allows you to look for keys at arbitrary levels of a map. In this case, you can use `map:find()` to return the Chinese title without knowing that it's in the titles map.

```
let $titles :=
  map {
    "titles": map {
      "english": "On Teaching XQuery to Digital
      Humanists",
      "chinese": "如何向數位人文學家教授XQuery"
    }
  }
return map:find($titles, "chinese")
```

Notice that `map:find()` returns an array, a concept we will introduce in detail below. In this case, you'll receive an array with a single member: ["如何向數位人文學家教授XQuery"]. However, if there are multiple keys with the same name at different locations in a map, the array you receive as a result will have multiple members. As a tip, you can use `array:flatten()` to convert the array you get back into a sequence. Flattening the array allows you to continue processing its members as items in a sequence, using the typical XQuery techniques you already know.

Maps can capture intricate nested structures, but we suggest limiting your use of maps to small pieces of data because XML is better at handling deeply nested structures, XML schemas are better at constraining them,