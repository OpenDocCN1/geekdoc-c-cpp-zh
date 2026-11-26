fit your needs, you can extend it, adding a new property or method. This might be very useful if you were creating a large script that used many strings.

You can add both properties and methods to an existing object by using the prototype keyword. (A *prototype* is another name for an object's definition, or constructor function.) The prototype keyword enables you to change the definition of an object outside its constructor function.

As an example, let's add a method to the String object definition. You will create a method called heading, which converts a string into an HTML heading. The following statement defines a string called title:

```
title = "Fred's Home Page";
```

This statement would output the contents of the title string as an HTML level 1 header:

```
document.write(title.heading(1));
```

Listing 17.4 adds a heading method to the String object definition that will display the string as a heading, and then displays three headings using the method.

# LISTING 17.4 Adding a Method to the String Object

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Test of Heading Method</title>
</head>
<body>
<script type="text/javascript">
function add_heading(level) {
 this = this.toString();
 text = this.toString();
 start = "<" + htm1 + ">";
 stop = "</" + htm1 + ">";
 return start + text + stop;
 }
String.prototype.heading = addhead;
document.write ("This is a heading 1".heading(1));
document.write ("This is a heading 2".heading(2));
document.write ("This is a heading 3".heading(3));
</script>
</body>
</html>
```