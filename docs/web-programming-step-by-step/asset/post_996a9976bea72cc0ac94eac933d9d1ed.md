
Array elements can be printed and can be embedded into interpreted strings. When embedding array elements into an interpreted string, {} braces must be used around the entire expression. For example, to print the second element of the `$autobots` array defined in the previous example, you could write the code shown in Example 5.56. The same notation can also be used to embed a single letter of a string variable, since string indexing uses the same square brackets as array indexing.

```
print "My favorite robot is ${autobots[1]}\n";  # Bumblebee
```

### Example 5.56 Array element in embedded string

## Array Functions

If you try to print the entire contents of an array, the word "Array" will be printed. More likely you want to print the values of the elements of the array. To produce such output, use the `print_r` function, which accepts an array as a parameter and prints its elements as output. The following example demonstrates `print_r`, enclosing its output in a `pre` element to retain its formatting:

```
<pre>
<?php
print_r($autobots);
?>
</pre>
```

```
Array:
(
    [0] => Optimus
    [1] => Bumblebee
    [2] => Jazz
    [3] => Ratchet
)
```

The `print_r` function is one of many built in array functions for examining and manipulating the contents of arrays. Some of the most useful are shown in Table 5.22, and Example 5.57 demonstrates the usage of several of the functions. One of the most commonly used array functions is `count`, which accepts an array as a parameter and returns the number of elements in the array.

```
$tas = array("MD", "BH", "KK", "HM", "jp");
for ($i = 0; $i < count($tas); $i++) {
    $tas[$i] = strtolower($tas[$i]);
}
# ( "md", "bh", "kk", "hm", "jp" )
$first = array_shift($tas);
# ( "bh", "kk", "hm", "jp" )
array_pop($tas);
# ( "bh", "kk", "hm" )
array_push($tas, "ms");
# ( "bh", "kk", "hm", "ms" )
array_reverse($tas);
# ( "ms", "hm", "kk", "bh" )
sort($tas);
# ( "bh", "hm", "kk", "ms" )
$best = array_slice($tas, 1, 2);
# ( "hm", "kk" )
```

### Example 5.57 Using array functions

As you can see in Example 5.57, it's relatively easy to add and remove elements from the start and end of an array using the `array_push`, `array_pop`, `array_shift`, and `array_unshift` functions. It's a bit less intuitive to remove the element at a particular index. You can use the `array_splice` function, which accepts your array, a starting index, a length, and a list of items to place there. If you don't provide any list of replacement items, the range is replaced with nothing. Example 5.58 demonstrates this idiom.

| Function | Description |
| :--- | :--- |
| array_diff(a1, a2, ...) | array containing elements found in a1 only |
| array_fill(start, length, val) | create array of many copies of a particular value |
| array_filter(a, f) | filter out elements based on the given function |
| array_flip(a) | new array with keys and their values swapped |
| array_intersect(a1, a2, ...) | array containing elements found in all others |
| array_key_exists(key, a) | returns TRUE if the given key index is found in array |
| array_map(f, a) | applies the given function to all elements |
| array_merge(a1, a2, ...) | array containing union of elements found in others |
| array_product(a) | multiply all elements and return product |
| array_push(a, val), array_pop(a) | add/remove elements from tail end of an array (for using an array as a stack) |
| array_unshift(a, val), array_shift(a) | add/remove elements from front of an array (for using an array as a list or queue) |
| array_rand(a), array_rand(a, count) | returns one or more randomly chosen indexes |
| array_reduce(a, f, init) | combine array's values using a joining function |
| array_reverse(a) | reverse order of elements in array and return result |
| array_search(val, a) | returns first index at which val is found, or FALSE |
| array_slice(a, start, len) | returns sub-array of given indexes only |
| array_splice(a, i, len, a2) | replace len elements at i in a with a2 |
| array_sum(a) | add all elements and return sum |
| array_unique(a) | returns new array with no duplicate values |
| count(a) | returns number of elements in array |
| explode(delim, s), implode(delim, a) | break a string into an array and put it back together |
| in_array(val, a) | returns TRUE if the given value is found |
| list($var1, $var2, ...) | unpacking the contents of an array into variables |
| range(start, end) range(start, end, step) | create array of numbers from start to end by step |
| rsort(a) | sorts an array into descending order, in-place |
| shuffle(a) | rearranges elements into random order, in place |
| sort(a) | sorts an array into ascending order, in-place |
| usort(a, f) | sort array elements based on the given function |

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

### Example 5.58 Removing elements from an array

Strings can be split or tokenized into arrays, such as converting “hello how are you” into the array (“hello”, “how”, “are”, “you”) and back again. The built-in explode and implode functions break apart a string into an array and merge an array into a unified string respectively. Example 5.59 shows the syntax and Example 5.60 demonstrates the usage of both functions.

```
$array = explode(delimiter, string);
$string = implode(delimiter, array);
```

### Example 5.59 Syntax template for exploding/imploding strings

```
$s = "UM CSE 190 M";
$a = explode(" ", $s);    # ("UM", "CSE", "190", "M")
$s2 = implode("...", $a); # "UM...CSE...190...M"
```

### Example 5.60 Exploding/imploding strings

PHP is built for complex text processing. For more complex string splitting and searching, later we’ll use a feature called regular expressions.

There’s one more useful array function we want to mention briefly, called list. The list function accepts a list of variable names as parameters and is usually used on the left side of an assignment (=) statement, with an array on the right side. A call to list is used to unpack the contents of the right-side array into the variables on the left side. The code in Example 5.61 demonstrates the list function. This is useful when you're dealing with an array but want to give names to each of its elements to refer to them later in your program. We'll use this function in this chapter's case study.

```php
$stooges = array("larry", "moe", "curly");
list($l, $m, $c) = $stooges; # $l = "larry", $m = "moe", $c = "curly"
```

### Example 5.61 Unpacking an array with the list function

## 5.4.4 The Foreach Loop

The contents of an array can be accessed using a for loop and an index variable to refer to each element. For example, the array_max function in Example 5.62 accepts an array as a parameter and returns the largest integer value in the array.

```php
function array_max($a) {
    $largest = $a[0];
    for ($i = 0; $i < count($a); $i++) {
        $largest = max($largest, $a[$i]);
    }
    return $largest;
}
```

### Example 5.62 Traversing array with for loop

Since array traversal loops like the above are so common, PHP has a special loop designed for iteration over arrays. The foreach loop is a convenient way to loop over each element of an array, storing each element into a temporary variable instead of accessing it by index. Example 5.63 shows the general syntax. Example 5.64 contains a rewritten array_max function using a foreach loop.

```php
foreach ($array as $element) {
    statements;
}
```

### Example 5.63 Syntax template for foreach loop

```php
function array_max($a) {
    $largest = $a[0];
    foreach ($a as $num) {
        $largest = max($largest, $num);
    }
    return $largest;
}
```

### Example 5.64 Traversing array with foreach loop

The foreach is useful and more pleasant to the eye than the classic for loop, but it does have limitations. For example, you cannot use a foreach loop to modify the elements, since the variable used during iteration is only a copy of the actual array element it represents. In the above code, if we'd tried to adjust the value of $num, it would have changed $num's value but not the value of the corresponding actual element in the array.

A foreach loop is also more pleasant to use than a for loop in cases where an array has non-contiguous indexes, such as the $autobots array from Example 5.55.
