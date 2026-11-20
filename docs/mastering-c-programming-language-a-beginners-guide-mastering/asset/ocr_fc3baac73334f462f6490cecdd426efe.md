# Syntax:

```
$this->load->helper('xml');
```

# Functions available

There are the following functions available:

+   xml_convert($str[, $protect_all = FALSE])

# Parameters:

+   $str (string): the text string to be transformed

+   $protect_all (bool): Whether all text that appears to be a possible entity, rather than numbered entities, such as &foo; should be protected.

# Returns:

string that has been translated to XML

# Return type: string

Using a text as input converts the following reserved XML characters to entities:

+   Ampersands: &

+   Less than and more significant than characters: <>

+   Single and double quotes: ""

+   Dashes: -

# Example:

```
$string = '<p>Here is a paragraph & an
entity ((</p>);';
$string = xml_convert($string);
echo $string;
```