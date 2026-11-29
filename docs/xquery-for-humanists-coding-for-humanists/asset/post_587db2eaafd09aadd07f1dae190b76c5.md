
```
xquery version "3.1";

let $article :=
map {
    "title": "On Teaching XQuery to Digital Humanists",
    "author": "https://orcid.org/0000-0003-0328-0792",
    "identifier": "10.4242/BalisageVol13.Anderson01"
}

return $article("title")
```

This gives us On Teaching XQuery to Digital Humanists, as anticipated—the value of the `title` entry. Does this syntax remind you of how we pass arguments to functions? Compare the syntax of looking up a value from a map to that of calling a single-parameter function, such as `fn:string-length ()`:

| Function Type | Example |
|---|---|
| Ordinary Function | `fn:string-length ("title")` |
| Map Function | `$article("title")` |

The first expression asks for the length of the string title, and the second queries our map for the entry whose key is title. In other words, both examples use "title" as their argument. The difference is that in the one example, $article is a variable containing a map, and in the other example, we are calling a built-in function. But the similarities are important: both examples use "title" as an argument. This similarity between the syntax for passing arguments to functions and looking up entries in maps is quite intentional: in XQuery, maps are actually a special kind of function, as they associate a set of keys with values. It may seem strange to think that the data stored in our map or of a variable like $article as a function, but it's true: maps are functions, so variables bound to maps are functions too! This concept and syntax might be hard to wrap your head around at first, but worry not. You can still use maps successfully while you develop your understanding of them.

There is a shorthand syntax for querying maps, which uses the *lookup operator*, a question mark (?). The lookup operator allows you to specify a key directly after the map (or variable representing the map). For example, `$article?title` is the lookup operator equivalent of the function call syntax used above, `$article("title")`. You can also use the *wildcard operator* (*) to return the values of all the keys in the map: `$article?*` returns `10.4242/BalisageVol13.Anderson01, https://orcid.org/0000-0003-0328-0792, On Teaching XQuery to Digital Humanists.`

Note for users of oXygen/Saxon: If you run into errors when using map or array functions, try adding the respective namespace for those functions: use `declare namespace map = "http://www.w3.org/2005/xpath-functions/map";` for map functions, and use `declare namespace array = "http://www.w3.org/2005/xpath-functions/array";` for array functions. You do not need to declare map and array namespaces when using BaseX or eXist since they're already statically declared.

Usually, when using the lookup operator you can enter the entry's key directly after the lookup operator. But in some limited circumstances, you need to enclose the entry's key in parentheses and quotation marks. This is only necessary if an entry's key contains spaces or punctuation.4

| Map Lookup Syntax Type | Example |
| :--- | :--- |
| Function call | `$article("title")` |
| Lookup operator (terse) | `$article?title` |
| Lookup operator (verbose) | `$article?("title with <funky @characters")` |

You can also use variables rather than literal values to look up entries. If the key for the entry we want to look up is stored in a variable, say `$key-to-look-up`, we can query the map for the entry with this key:

```
xquery version "3.1";
let $key-to-look-up := "title"
let $Article :=
map {
    "title": "On Teaching XQuery to Digital Humanists",
    "author": "https://orcid.org/0000-0003-0328-0792",
    "identifier": "10.4242/BalisageVol13.Anderson01"
}
return $Article($key-to-look-up)
```

Note that when looking up a key by variable like this, we can't use the lookup operator syntax, as in $Article?$key-to-look-up. We have to use the function call syntax.

There is one significant difference between the function call and the lookup operator methods of querying maps. The function call syntax works with a single item, whereas the lookup operator can handle sequences. So if you have a sequence of arguments (since you might want to look up multiple entries at once), you'll need to use the lookup operator rather than functional call syntax. For example, if you bind the sequence ("identifier", "author") to a $keys variable, then you must use the lookup syntax in your return clause: $Article?($keys). (You'll get an error if you try to use the lookup operator with a sequence, as in $Article? ("identifier", "author").)

One last point: A key can only be used once in a given map. Put another way, each entry in a map must have a unique key. This allows you to retrieve a single entry when you look up a key. What if your article has been translated and has two titles? You could use two keys, title-english and title-chinese. Or you could place both titles into an array, as we will learn shortly. For now, let's illustrate a third example: Changing the title entry's key to the plural—titles—and changing its value from the original English title to a map containing the two titles as its entries.

```
map {
    "titles": map {
        "english": "On Teaching XQuery to Digital Humanists",
        "chinese": "如何給數位人文研究者教 XQuery"
    }
}
```

To look up the Chinese title with the lookup operator, we can use the expression

```
$article?titles?chinese.
```

What happens if you don't know the structure of the map, but you want to find the value of a particular key? With maps, there is no equivalent of the XPath descendant-or-self axis to return all entries of a given name wherever they appear in a map's hierarchy; the map lookup operator limits you to descending each level of the hierarchy: `?titles?chinese`. However, there is a function called `map:find()` that allows you to look for keys at arbitrary levels of a map. In this case, you can use `map:find()` to return the Chinese title without knowing that it's in the titles map.

```
let $titles :=
  map {
    "titles": map {
      "english": "On Teaching XQuery to Digital Humanists",
      "chinese": "如何向數位人文學家教授XQuery"
    }
  }
return map:find($titles, "chinese")
```

Notice that `map:find()` returns an array, a concept we will introduce in detail below. In this case, you'll receive an array with a single member: ["如何向數位人文學家教授XQuery"]. However, if there are multiple keys with the same name at different locations in a map, the array you receive as a result will have multiple members. As a tip, you can use `array:flatten()` to convert the array you get back into a sequence. Flattening the array allows you to continue processing its members as items in a sequence, using the typical XQuery techniques you already know.

Maps can capture intricate nested structures, but we suggest limiting your use of maps to small pieces of data because XML is better at handling deeply nested structures, XML schemas are better at constraining them, and XPath is richer at querying them. Also, the entries in a map are not ordered, so you can't count on your XQuery processor to ensure that the English title will always precede the Chinese title. Nor can you ask for, say, the third entry in a map.

To sum up, we can use maps to store bits of information in a lightweight data structure, and we can look up the values we place in the map by the key's value.

## 7.2.3 Arrays

Another data structure in XQuery, arrays are a companion to maps in many ways, but arrays have some properties that resemble sequences. Like sequences, arrays hold a group of items together in order, and you can retrieve these items by their position in the set. Unlike sequences, however, arrays do not flatten when you put two or more together. This allows arrays to handle more complex, nested data structures than sequences.⁵

There are two ways of constructing arrays. The first way, using a direct constructor, looks very similar to building a sequence. You simply put a set of square brackets around a list of comma-separated values. Remember our country example above? “China”, “Russia”, “Japan”, “Mexico”, “Canada”, “United States.” Let’s turn those country names into an array.

```
xquery version "3.1";

let $countries := [ "China", "Russia", "Japan", "Mexico", "Canada", "United States"]
return $countries
```

The other way of building arrays uses the array keyword followed by a set of curly braces containing the items:

```
array { "China", "Russia", "Japan", "Mexico", "Canada", "United States" }
```

In many cases, these methods of constructing arrays are identical. However, there are some rare cases where they’ll function differently, particularly when adding a sequence as a member of an array. Check out
