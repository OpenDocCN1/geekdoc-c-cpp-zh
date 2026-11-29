The example also shows the usage of the unset method, which forcibly removes a single index from an array. However, unlike array_splice, this does not shift other elements over to cover the index of the removed element. Instead it actually leaves a hole in the array, with no element at the vacated index. Notice in the output that the second print_r output text has an element at index [0] and [2] but not at [1]; bizarre. This generally isn't what you want, so we recommend array_splice instead.

```
<pre>
<?php
$grades = array(50, 60, 70, 80, 90, 100);

# removal 1: splice (replaces a range with nothing) (recommended)
array_splice($grades, 2, 3);
print "grades array contains " . count($grades) . " elements.\n";
print_r($grades);

# removal 2: unsetting an element (makes a hole in the array)
unset($grades[1]);
print "grades array contains " . count($grades) . " elements.\n";
print_r($grades);
?>
</pre>
```

grades array contains 3 elements.
Array
(
    [0] => 50
    [1] => 60
    [2] => 100
)

grades array contains 2 elements.
Array
(
    [0] => 50
    [2] => 100
)

# Example 5.58 Removing elements from an array

Strings can be split or tokenized into arrays, such as converting “hello how are you” into the array (“hello”, “how”, “are”, “you”) and back again. The built-in explode and implode functions break apart a string into an array and merge an array into a unified string respectively. Example 5.59 shows the syntax and Example 5.60 demonstrates the usage of both functions.

```
$array = explode(delimiter, string);
$string = implode(delimiter, array);
```

# Example 5.59 Syntax template for exploding/imploding strings

```
$s = "UM CSE 190 M";
$a = explode(" ", $s);    # ("UM", "CSE", "190", "M")
$s2 = implode("...", $a); # "UM...CSE...190...M"
```

# Example 5.60 Exploding/imploding strings

PHP is built for complex text processing. For more complex string splitting and searching, later we’ll use a feature called regular expressions.

There’s one more useful array function we want to mention briefly, called list. The list function accepts a list of variable names as parameters and is usually used on the left side of an assignment (=) statement, with an array on the right side. A call to list is used to unpack the contents of