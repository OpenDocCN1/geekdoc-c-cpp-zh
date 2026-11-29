

```html
<form action="process.php" method="post">
<div>
<input type="radio" name="ccard" value="visa" checked="checked" />
Visa
<input type="radio" name="ccard" value="mastercard" /> MasterCard
<input type="radio" name="ccard" value="discover" /> Discover <br />
Credit card number:
<input type="text" name="ccnumber" size="20" /> <br />
<label>
<input type="checkbox" name="express" />
Express shipping? ($10 extra)
</label> <br />
<input type="submit" />
</div>
</form>
```

- The parameter named ccard has value mastercard
- The parameter named ccnumber has value 4000100020003000
- The parameter named express has value on

## Example 6.33 Processing form with checkbox

If the box is unchecked when the form is submitted, the parameter express will not be submitted and therefore there will be no value at index "express" in the $_POST array. In that case we would instead see the output shown in Example 6.34.

- The parameter named ccard has value mastercard
- The parameter named ccnumber has value 4000100020003000

## Example 6.34 Form output when checkbox is unchecked

Your form-processing code probably should produce different output for express vs. non-regular customers. You might be tempted to write a statement such as:

```php
if ( $_POST["express"] == "on") { # this does not work
}
```

![](img/b9238616310716971170a44e5b96fc70_254_0.png)

However, this code will cause warning messages to appear if the user does not check the box. Because express may not be submitted, there might not be a value stored in $_POST at index ["express"]. And if a variable is unset like that, you can't check to see if it is equal to a value like "on". PHP has a function named isset that you can use to test whether a given variable has been set and has any value. The proper test is the following:

```php
if ( isset($_POST["express"]) ) {
... 
}
```

Example 6.35 shows a new version of process.php demonstrating a test that uses isset to display a different message to express customers. The output shown is what would appear if the user chooses a card type of MasterCard, types a number of 4000100020003000, checks the express shipping box, and submits the form.

```php
<?php
$creditcard = $_POST["ccard"];
$ccnum = $_POST["ccnumber"];
?>
<!DOCTYPE html>
<html>
<head>
<title>Credit Card Billings</title>
</head>
<body>
<h1>Thank You</h1>
<p>
Your <?=$creditcard ?> card, number <?=$ccnum ?>, has
been successfully charged $1,000,000. Thank you!
</p>
<?php
if (isset($_POST["express"])) {
?>
<p>Thanks for using express shipping.
Your card was charged an additional $10.
</p>
<?php
}
?>
</body>
</html>
```

Thank You

Your mastercard card, number 4000100020003000, has been successfully charged $1,000,000. Thank you!

Thanks for using express shipping. Your card was charged an additional $10

## Example 6.35 Form that processes checkbox

## Security Note

- HTML-encode query parameters

![](img/b9238616310716971170a44e5b96fc70_255_0.png)

Believe it or not, the simple form processing examples we've shown contain a major security problem! Our process.php code reads the query parameters and immediately echoes them back in the resulting page. But if the user types HTML tags as the credit card number, those tags will be injected into the process.php result page. This can be dangerous because it allows the form submitter to inject text, HTML tags, and/or images into your page. Before placing any PHP programs that process forms onto public web pages, you may want to look up more information about the htmlspecialchars function that encodes these values into HTML-safe equivalents.

```php
$name = htmlspecialchars($_POST["name"]); # prevent HTML injection
?>
<h1>Welcome, <?=$name ?></h1>
```

For a much more thorough discussion of security and HTML forms, see the Security chapter.

One special case for query parameters is when the form has a select box with the multiple attribute enabled, as in the code of Example 6.36. In this case, more than one value from the list may have been selected by the user.

```html
<select name="vehicletype[]" size="4" multiple="multiple">
<option>Truck</option>
<option>SUV</option>
<option>Car</option>
<option>Hybrid</option>
<option>Motorcycle</option>
</select>
```

## Example 6.36 Form with select box with multiple attribute

PHP represents this by having the index in $_GET or $_POST store an array instead of a single value. Your PHP code can access this array by first pulling it out of the request associative array and then looping over its elements to process them as you see fit, as shown in Example 6.37.

```php
$vehicles = $_POST["vehicletype"];
for ($i = 0; $i < count($vehicles); $i++) {
print "You selected the following vehicle: {$vehicles[$i]}\n";
}
```

## Example 6.37 Accessing multiple selected elements

## 6.4.3 Processing Uploaded Files

Though almost all query parameters are stored into PHP's $_GET and $_POST arrays, uploaded files are handled differently. A two-dimensional superglobal associative array named $_FILES stores information about any uploaded files. The keys of the $_FILES array are the names of any file input parameters. For example, if your form has an input tag with a type of "file" and a name of "bizreport", there will be a value stored in $_FILES["bizreport"].

Here's where it gets confusing: The values associated with each key in $_FILES are themselves associative arrays, whose keys are various attributes about the file such as "name" and "size". So if you uploaded a 1066-byte file named "sales.txt" for that bizreport file parameter, the following statements would be true:

- $_FILES["bizreport"]["name"] == "sales.txt"
- $_FILES["bizreport"]["type"] == "text/plain"
- $_FILES["bizreport"]["size"] == 1066

It's easier to understand with a complete example. Recall Example 6.25's form seen in the Uploading Files section earlier in this chapter, displayed again here as Example 6.38. We've set the form's action to a new page we'll create called upload.php.

```html
<form action="upload.php" enctype="multipart/form-data" method="post">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
Your picture:
<input type="file" name="pic" size="60" /> <br />
<input type="submit" value="Submit Preferences" />
</fieldset>
</form>
```

## Example 6.38 File upload form

The initial contents of upload.php are shown in Example 6.39, which also shows the output that would result if the user typed a name of Suzi, a meal of pizza, and uploaded a 3023-byte file named smiley.jpg for her image.

```php
<pre>
<?php
print_r($_POST);
print "\ncontents of FILES array:\n";
print_r($_FILES);
?>
</pre>
Array
(
    [name] => Suzi
    [meal] => pizza
)
contents of FILES array:
Array
(
    [pic] => Array
        (
        [name] => smiley.jpg
        [type] => image/jpeg
        [tmp_name] => /private/var/tmp/php398.tmp
        [error] => 0
        [size] => 3023
        )
)
```

## Example 6.39 Contents of upload.php

It's one thing to print information about the file that was uploaded, but how do you actually access and process that file on the server? That's where it gets a little tricky. When the user uploads a file, PHP doesn't save it in your program's current directory with its uploaded file name; this would pose a security risk, because users could upload PHP scripts and other files and then cause the server to execute them. Instead, PHP stores the uploaded file in a temporary directory with a nonsensical file name like php398.tmp. You can find out any uploaded file's temporary file name by accessing the "tmp_name" within the associative array for that query parameter inside $_FILES. In other words:

`$_FILES["parameter"]["tmp_name"]`

If your program wants to store the file in a more permanent location, you need to use the move_uploaded_file function, which accepts two parameters: a source and destination filename.

You should also use the is_uploaded_file function to make sure the file was uploaded successfully to the server before trying to move it. Table 6.11 summarizes these functions.

| Function | Description |
| :--- | :--- |
| is_uploaded_file(f) | returns TRUE if the given file name exists and represents an uploaded temporary file |
| move_uploaded_file(f, dst) | moves an uploaded file from its temporary location to a location you specify |

Table 6.11 PHP uploaded file functions

Our overall suggested template for grabbing and saving an uploaded file is the following:

```php
if (is_uploaded_file($_FILES["parameter"]["tmp_name"])) {
    move_uploaded_file($_FILES["parameter"]["tmp_name"],
        "destination filename");
}
```

For example, suppose we want to save each image the user uploads into our images/ subdirectory on the server. We'll give the image a file name related to that of the user who uploads it. Once we save the image, we'll display all user-uploaded images on the page, each in its own img tag.

```php
<?php
$name = $_POST["name"];
if (is_uploaded_file($_FILES["pic"]["tmp_name"])) {
    move_uploaded_file($_FILES["pic"]["tmp_name"], "images/$name.jpg");
}
foreach (glob("images/*.jpg") as $image) {
    ?>
    <img src="<?=$image ?>" alt="user image" /> <?=$image ?> <br />
    <?php
}
?>
```

## Example 6.40 File upload processing code

## Self-Check

- 14. What is a superglobal? What is the difference between an associative array and normal array?
- 15. What PHP expression will retrieve the value of the GET query parameter named address? How can you check to see whether the user has checked a checkbox for a parameter named vegetarian?
- 16. Assume that the user has submitted a name with a query parameter of name, and an age with a parameter of age. Write PHP code to process this and display a message such as: "Hello Jim, you are 47. That is old!" or, "Hello Suzy, you are 19. What a whipper-snapper!"
- 17. What superglobal array contains information about uploaded files? What code would grab an uploaded file from a query parameter turnin and save it to a filename of hw/hw1.java?
- 18. What code would ensure that the previous problem's uploaded file would only be accepted if it had a file name that ends with .java and a file size of at least 256 bytes?

