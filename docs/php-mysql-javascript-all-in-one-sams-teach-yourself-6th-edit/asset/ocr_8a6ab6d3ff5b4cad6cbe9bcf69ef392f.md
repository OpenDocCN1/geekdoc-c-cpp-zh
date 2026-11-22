In this case, the output will be

```
Array
```

because the master element indeed holds an array as its content. To really get to the content you want (that is, the specific information found within the inner array element), you need to access the master element index position plus the associative name of the value you want to view.

Take a look at this example:

```
echo $characters[1]['occupation'];
```

It prints this:

```
superhero
```

If you add the following lines to the end of the code in Listing 12.5, it prints the information stored in each element, with an added line displayed in the browser for good measure:

```
foreach ($characters as $c) {
    while (list($k, $v) = each ($c)) {
        echo "$k ... $v <br>";
    }
    echo "<hr>";
}
```

The foreach loop is concerned with the master array element, $characters. It loops through this array and assigns the temporary name $c to the element contained within each position. Next, the code begins a while loop. This loop uses two functions to extract the contents of the inner array. First, the list() function names placeholder variables, $k and $v, which will be populated with the keys and values gathered from the each() function. The each() function looks at each element of the $c array and extracts the information accordingly.

The echo statement simply prints each key and value ($k and $v) extracted from the $c array using the each() function and adds a line break for display purposes. Figure 12.1 shows the result of this file, called mdarray.php.