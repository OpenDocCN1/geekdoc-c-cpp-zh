# CAUTION

There used to be a <u> tag for creating underlined text, but there are a couple of reasons not to use it now. First off, users expect underlined text to be a link, so they might get confused if you underline text that isn’t a link. Second, the <u> tag is deprecated, which means that it has been phased out of the HTML language, as has the <strike> tag. Browsers are still supported in web browsers and likely will be for quite a while, but using CSS is the preferred approach to creating underlined and strikethrough text. In HTML5, deleted text can be surrounded by the <strike> tag pair, which will render as text with a strikethrough.

+   - `<tt>/<tt>`—Monospaced text (typewriter font) not present in HTML5 because font appearance is better controlled by CSS
+   - `<pre>/<pre>`—Monospaced text, preserving spaces and line breaks

![](bbox=[0.32, 0.22, 0.73, 0.45])

FIGURE 5.1 Here's what the character formatting from Listing 5.1 looks like.

# LISTING 5.1 Special Formatting Tags

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>The Miracle Product</title>
</head>
<body>
<p>
New <sup>Super</sup>/<sup>strong</sup>Strength/strong H<sub>sub</sub>2<sub>/sub>0
<em>plus</em>/<em>will knock out any stain, big or small.</em> or
<small>small</small>/<br />Look for new
<sup>Super</sup>/<sup>strong</sup>Strength/<b> H<sub>sub>2<sub>/sub>0 <i>plus</i>/i>
in a stream near you.
</p>
</body>
</html>

<tt>NUTRITION INFORMATION<<tt> (void where prohibited)
</p>
<pre>
Calories Grams USRDA
/Serving of Fat Moisture
Regular 3 4 100%
Unleaded 3 2 100%</pre>
```

| Calories /Serving | Grams of Fat | USRDA Moisture |
|---|---|---|
| Regular | 3 | 4 | 100% |
| Unleaded | 3 | 2 | 100% |