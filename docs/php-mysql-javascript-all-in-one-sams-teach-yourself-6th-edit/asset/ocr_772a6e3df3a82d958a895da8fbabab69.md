NOTE
You will learn more about calling functions in Chapter 13.

# LISTING 12.1 Testing the Type of a Variable

```
1: <?php
2: $testing; // declare a NULL value
3: echo "is null? ".is_null($testing); // checks if null
4: echo "<br>";
5: $testing = 5;
6: echo "Testing = 5";
7: echo "is an integer? ".is_int($testing); // checks if integer
8: echo "<br>";
9: $testing = "five";
10: echo "is a string? ".is_string($testing); // checks if string
11: echo "<br>";
12: $testing = 5.024;
13: echo "is a double? ".is_double($testing); // checks if double
14: echo "<br>";
15: $testing = true;
16: echo "is boolean? ".is_bool($testing); // checks if boolean
17: echo "<br>";
18: $testing = array('apple', 'orange', 'pear');
19: echo "is an array? ".is_array($testing); // checks if array
20: echo "<br>";
21: echo "is numeric? ".is_numeric($testing); // checks if numeric
22: echo "<br>";
23: echo "is a resource? ".is_resource($testing); // checks if a resource
24: echo "<br>";
25: echo "is an array? ".is_array($testing); // checks if an array
26: echo "<br>";
27: ?>
```

Put these lines into a text file called testtype.php and place this file in your web server document root. When you access this script through your web browser, it produces the following output:

```
is null? 1
is an integer? 1
is a string? 1
is a double? 1
is boolean? 1
is an array? 1
is numeric?
is a resource?
is an array? 1
```