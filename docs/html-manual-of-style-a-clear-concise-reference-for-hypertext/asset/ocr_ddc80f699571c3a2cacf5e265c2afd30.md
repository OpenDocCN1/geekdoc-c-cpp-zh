affected! This is illustrated in Example 3.7 using the self-describing element trick of Example 3.5.

# Example 3.7: Using keyword font property values

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.7</title>
<style type="text/css">
body { padding: 24px; }
p:before { content: attr(style); }
</style>
</head>
<body>
<p style="font: bold x-small sans-serif;"><br/>
<span style="font: caption;"><br/>
<span style="font: small-caption;"><br/>
<span style="font: icon;"><br/>
<span style="font: menu;"><br/>
<span style="font: message-box;"></span>
</p>
<p style="font: bold x-large sans-serif;"><br/>
<span style="font: caption;"><br/>
<span style="font: small-caption;"><br/>
<span style="font: icon;"><br/>
<span style="font: menu;"><br/>
<span style="font: message-box;"></span>
</p>
</body>
</html>
```

Figure 3.7 shows how the keyword font properties of Example 3.7 appear in a browser. Note how the second paragraph has expanded line height but the displayed font sizes are the same as the first paragraph.