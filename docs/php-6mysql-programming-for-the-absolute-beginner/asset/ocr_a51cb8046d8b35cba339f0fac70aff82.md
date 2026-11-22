```
$cap = $stateCap["Alaska"];
print <<<HERE

<h2>State Capital</h2>
<dl>
<dt>Alaska</dt>
<dd>$cap</dd>
</dl>
HERE;
```

Once again, the array's index is a quoted string. The associative form is terrific for data like this. In essence, it lets you "look up" the capital city if you know the state name.

# IN DIZZY-ARRAY

If all this associative array talk is making you dizzy, don't panic. It's just a new name for something you're very familiar with. Think about the way HTML attributes work. Each tag has a number of attributes that you can use in any order. For example, a standard button might look like this:

```
<input type = "button"
value = "Save the world. ">
```

This button has two attributes. Each attribute is made up of a name/value pair. The keywords type and value are names (or indices, or keys, depending on how you want to think of it) and the terms button and Save the world. are the values associated with those names. Cascading style sheets (CSS) use a different syntax for exactly the same idea. The CSS element indicates a series of modifications to the paragraph tag:

```
p (background-color:red;
color:yellow;
font-size:14pt)
```

While the syntax is different, the same pattern applies. The critical part of a CSS definition is a list of name/value pairs.

Associative arrays naturally pop up in one more place. As information comes into your program from an HTML form, it comes in as an associative array. The name of each