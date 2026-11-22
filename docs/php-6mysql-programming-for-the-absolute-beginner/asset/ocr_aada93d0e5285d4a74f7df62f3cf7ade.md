```
<style type = "text/css">
body{
background-color: darkred;
color: white;
font-family: "Brush Script MT", script;
font-size: 1.5em;
text-align: center;
}
</style>

</head>
<body>
<div>
<?php
$fp = fopen("sonnet76.txt", "r");

//first line is title
$line = fgets($fp);
print "<h1>$line</h1>\n";

//print rest of sonnet
while (!feof($fp)){
$line = fgets($fp);
print "$line <br />\n";
} // end while

fclose($fp);

?>
</div>
</body>
</html>
```

# Beautifying Output with CSS

CSS styles are the best way to improve text appearance. By setting up a simple style sheet, I very quickly improve the sonnet's appearance without changing the text. Notice especially how I indicated multiple fonts in case my preferred font was not installed on the user's system.