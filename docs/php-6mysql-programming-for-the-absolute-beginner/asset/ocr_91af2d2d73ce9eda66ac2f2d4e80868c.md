element becomes an index, and the value of that form element is translated to the value of the array element. Later in this chapter you see how to take advantage of this.

As associative array is simply a data structure used when the name/value relationship is the easiest way to work with some kind of data.

# Building an Associative Array with the array() Function

If you know the values you want in your array, you can use the array() function to build an associative array. However, building associative arrays requires a slightly different syntax than the garden variety arrays you encountered in Chapter 4.

I build the $worldCap array using the array() syntax:

```
```php
$worldCap = array(
"Albania"=>"Tirana",
"Japan"=>"Tokyo",
"United States"=>"Washington DC"
);
```
```

The array() function requires the data when you are building an ordinary array, but doesn't require specified indices. The function automatically generates each element's index by grabbing the next available integer. In an associative array, you are responsible for providing both the data and the index.

The general format for this assignment uses a special kind of assignment operator. The -> operator indicates that an element holds some kind of value. I generally read it as holds, so you can say "Japan holds Tokyo". In other words, "Japan" => "Tokyo" indicates that PHP should generate an array element with the index "Japan" and store the value "Tokyo" in that element. You can access the value of this array just like any other associative array:

```
```php
$cap = $worldCap["Japan"];
```
```

```
```php
print <<<HERE
<h2>World Capital</h2>
<dl>
<dt>Japan</dt>
<dd>$cap</dd>
</dl>
HERE;
```
```