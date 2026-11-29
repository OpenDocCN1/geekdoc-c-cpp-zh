```
$show = "Star Trek";    # global
function downgrade() {
    global $show;
    $suffix = " Voyager";   # local
    $show = "$show$suffix";
    print "$show\n";
}
```

# Example 5.46 Global variable

Referring to globals should not be used as a substitute for proper parameter passing. Normally globals contain important values meant to be considered constants to be used throughout your code.

Also note that variable scope is completely unrelated to the start and end of PHP <?php ... ?> blocks, so a variable declared in an earlier PHP block is also visible in later PHP blocks in the same page, as shown in Example 5.47. In that example, the variable $firstname is declared in the first PHP block, and then it is used successfully in a later block.

```
<?php
$firstname = "Victoria";
?>
<p>Hello, world!</p>
<?php
# $firstname is still in scope here
$fullname = "$firstname Kirst";
?>
<p>Your full name is <?= $fullname ?></p>
```

Hello, world!
Your full name is Victoria Kirst

# Example 5.47 Scope across PHP blocks

# 5.4.2 Including Files

PHP has a statement named include that you can use to inject a file's contents into your page. If the injected file's contents are HTML code, the HTML is displayed on your page. If its contents are PHP code, the code will be executed, and any variables or functions it declares will now be available to any of your subsequent code. The following is the syntax for the include function:

```
include("filename");
```

# Example 5.48 Syntax template for include statement

You can use include as a powerful way to eliminate redundancy at the file level. For example, you may have several pages that have a common header or share a common large block of content. Or you may have written useful uility functions and code that you'd like to call in several pages. In either case, you can place the common content into a separate file and have each page include it.

Suppose you have two pieces of important HTML and PHP code whose content you want to include in several pages on your overall web site. The first reused piece of code is a quote from a poem,