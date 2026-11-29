```
<div id="main">
<p>
<img class="hoveringicon" src="images/starhome.png" alt="starhome" />
Starhome Sprinter is ...
</p>
<p>Starhome's theme song says, "Everyperson! Everyperson!"</p>
</div>

img.hoveringicon {
float: left;
margin-right: 1em;
}

#main {
border: 2px solid black;
overflow: hidden;
}
```

![](bbox=[0.04, 0.33, 0.92, 0.48])

**Common Error**
Floating element too late in the page

If you specify a floating piece of content after another block element, it will appear below that element. Web developers new to using the float property encounter this when trying to make a floating element appear directly to the right of another element just before it on the page. Notice how the smiley face appears below the paragraph in Example 4.26.

```
<div id="main">
This is some text <br /> that spans two lines
<img id="logo" src="images/smiley.png" alt="smiley" />
</div>

#logo { float: right; }
#main { border: 2px solid black; overflow: hidden; }
```

![](bbox=[0.04, 0.76, 0.92, 0.86])

The problem occurs even if we put the two lines of text into a paragraph and set a small width value on the paragraph. The proper fix is to define the logo image before the text in the HTML, so its floating position is established before the text is drawn by the browser, as shown in Example 4.27.