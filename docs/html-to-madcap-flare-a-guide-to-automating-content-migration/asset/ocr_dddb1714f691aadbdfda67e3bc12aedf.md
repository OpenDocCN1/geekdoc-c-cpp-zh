```
$char = $json[$i];
$new_line_level = NULL;
$post = "";
if ( $ends_line_level !== NULL ) {
    $new_line_level = $ends_line_level;
    $ends_line_level = NULL;
}
if ( $char == '"' && $prev_char != '\\' ) {
    $in_quotes = !$in_quotes;
} else if ( !$in_quotes ) {
    switch ( $char ) {
    case '}': case ']':
        $level--;
        $ends_line_level = NULL;
        $new_line_level = $level;
        break;
    case '(': case '[':
        $level++;
    case ',':
        $ends_line_level = $level;
        break;
    case ':':
        $post = " ";
        break;
    case " ": case "\\t": case "\\n": case "\\r":
        $char = "";
        $ends_line_level = $new_line_level;
        $new_line_level = NULL;
        break;
    }
}
if ( $new_line_level !== NULL ) {
    $result .= "\\n".str_repeat( "\\t", $new_line_level );
}
$result .= $char.$post;
$prev_char = $char;
}
return $result;
}
?>
```

+   1 Pass the input file name as a parameter to this function.

+   2 The <pre> tag must have a class attribute set to json.

+   3 Invoke the pretty_print function, which formats the contents of the <pre> tag.