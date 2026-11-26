Normally, a timeout only happens once because the statement you specify in the setTimeout statement is only executed once. But often, you'll want your statement to execute over and over. For example, your script might be updating a clock or a countdown and need to execute once per second.

You can make a timeout repeat by issuing the setTimeout( ) method call again in the function called by the timeout. Listing 20.3 shows an HTML document that demonstrates a repeating timeout.

# LISTING 20.3 Using Timeouts to Update a Page Every Two Seconds

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
    "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
    <title>Timeout Example</title>
    <script type="text/javascript">
    var counter = 0;

    // call Update function 2 seconds after first load
    ID=window.setTimeout('Update();',2000);

    function Update() {
        counter++;
        textField = document.getElementById("showText");
        textField.innerHTML = "The counter is now at " + counter;
        // set another timeout for the next count
        ID=window.setTimeout('Update();',2000);
    }
    </script>
</head>
<body>
<h1>Timeout Example</h1>
<p>The counter will update every two seconds.</p>
<p>Press RESET or STOP to restart or stop the count.</p>
<hr />
<form name="form1">
    <p id="showText"></p>
    <div><input type="button" value="RESET"
        onclick="counter = 0;" />
        <input type="button" value="STOP"
        onclick="window.clearTimeout(ID);" />
    </div>
</form>
</body>
</html>
```

CAUTION Like event handlers, timeouts use a JavaScript statement within quotation marks. Make sure that you use a single quote (apostrophe) on each side of each string within the statement, as shown in the preceding example.