You should also use the is_uploaded_file function to make sure the file was uploaded successfully to the server before trying to move it. Table 6.11 summarizes these functions.

| Function | Description |
| :--- | :--- |
| is_uploaded_file(f) | returns TRUE if the given file name exists and represents an uploaded temporary file |
| move_uploaded_file(f, dst) | moves an uploaded file from its temporary location to a location you specify |

Table 6.11 PHP uploaded file functions

Our overall suggested template for grabbing and saving an uploaded file is the following:

```
```php
if (is_uploaded_file($_FILES["parameter"]["tmp_name"])) {
    move_uploaded_file($_FILES["parameter"]["tmp_name"],
        "destination filename");
}
```
```

For example, suppose we want to save each image the user uploads into our images/ subdirectory on the server. We'll give the image a file name related to that of the user who uploads it. Once we save the image, we'll display all user-uploaded images on the page, each in its own img tag.

```
```php
<?php
$name = $_POST["name"];
if (is_uploaded_file($_FILES["pic"]["tmp_name"])) {
    move_uploaded_file($_FILES["pic"]["tmp_name"], "images/$name.jpg");
}
foreach (glob("images/*.jpg" as $image) {
    ?>
    <img src="=?= $image ?" alt="user image" /> <? = $image ?> <br />
    <?php
}
?>
```
```

Example 6.40 File upload processing code

# Self-Check

+   14. What is a superglobal? What is the difference between an associative array and normal array?
+   15. What PHP expression will retrieve the value of the GET query parameter named address? How can you check to see whether the user has checked a checkbox for a parameter named vegetarian?
+   16. Assume that the user has submitted a name with a query parameter of name, and an age with a parameter of age. Write PHP code to process this and display a message such as: "Hello Jim, you are 47. That is old!" or, "Hello Suzy, you are 19. What a whipper-snapper!"
+   17. What superglobal array contains information about uploaded files? What code would grab an uploaded file from a query parameter turnin and save it to a filename of hw/hw1.java?
+   18. What code would ensure that the previous problem's uploaded file would only be accepted if it had a file name that ends with .java and a file size of at least 256 bytes?