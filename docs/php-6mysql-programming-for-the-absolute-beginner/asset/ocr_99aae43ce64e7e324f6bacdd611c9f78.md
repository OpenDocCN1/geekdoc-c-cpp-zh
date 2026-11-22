```
} // end foreach
$output .= <<<HERE
<div>
</body>
</html>
HERE;
```

```
//save the index to the local file system
$fp = fopen("imageIndex.html", "w");
fputs ($fp, $output);
fclose($fp);
//readFile("imageIndex.html");
```

```
print <<<HERE
<p>
<a href = "$dirName/imageIndex.html">
image index
</a>
</p>
```

```
HERE;
?>
</body>
</html>
```