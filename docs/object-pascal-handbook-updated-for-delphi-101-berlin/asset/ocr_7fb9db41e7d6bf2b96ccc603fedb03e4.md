If we take the subrange 1..3, the possible values of the set based on it include only 1, only 2, only 3, both 1 and 2, both 1 and 3, both 2 and 3, all the three values, or none of them.

A variable usually holds one of the possible values of the range of its type. A set-type variable, instead, can contain none, one, two, three, or more values of the range. It can even include all of the values.

Here is an example of a set:

```
```pascal
type
  TSuit = (Club, Diamond, Heart, Spade);
  TSuits = set of TSuit;
```
```

Now I can define a variable of this type and assign to it some values of the original type. To indicate some values in a set, you write a comma-separated list, enclosed within square brackets. The following code shows the assignment to a variable of several values, a single value, and an empty value:

```
```pascal
var
Cards1, Cards2, Cards3: TSuits;
begin
  Cards1 := [Club, Diamond, Heart];
  Cards2 := [Diamond];
  Cards3 := [];
```
```

In Object Pascal, a set is generally used to indicate several nonexclusive flags. For example a value based on a set type is the style of a font. Possible values indicate a bold, italic, underline, and strike-through font. Of course the same font can be both italic and bold, have no attributes, or have them all. For this reason it is declared as a set. You can assign values to this set in the code of a program as follows:

```
```pascal
Font.Style := []; // no style
Font.Style := [fsBold]; // bold style only
Font.Style := [fsBold, fsItalic]; // two styles active
```
```

# Set Operators

We have seen that sets are a very Pascal-specific user defined data type. That’s why the set operators are worth a specific coverage. They include union (+), difference (-), intersection (*), membership test (in), plus some relational operators.

To add an element to a set, you can make the union of the set with another one that has only the elements you need. Here’s an example related to font styles:

```
```pascal
// add bold
Style := Style + [fsBold];
// add bold and italic, but remove underline if present
Style := Style + [fsBold, fsItalic] - [fsUnderline];
```
```