# TIP

If you don't include any align attribute in an <img /> tag, the bottom of the image will line up with the baseline of any text next to it. That means you never actually have to type style="vertical-align: baseline" because it is assumed by default. However, if you specify a margin for the image and want the alignment to be a bit more exacting with the text, you might want to explicitly set the vertical-align attribute to text-bottom. Take a look at the last image shown in Figure 8.15 to see an example of the text appearing slightly below the image due to the image margin—this is a result of the baseline setting for vertical-align.

# LISTING 8.4 Using vertical-align Styles to Align Text with Images

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Small But Mighty Spectacular Yosemite Views</title>
</head>
<body>
<h1>Small But Mighty Yosemite Views</h1>
<p><img src="elcap_sm.jpg" alt="El Capitan" width="100"
height="75" style="vertical-align:text-top;" />El
Capitan/strong> is a 3,000-foot (910 m) vertical rock formation
in Yosemite National Park./p>
<p><img src="tunnelview_sm.jpg" alt="Tunnel View" width="100"
height="80" style="vertical-align:text-bottom;" />Tunnel
View/strong> looks east into Yosemite Valley./p>
<p><img src="upperfalls_sm.jpg" alt="Upper Yosemite Falls"
width="100" height="100" style="vertical-align:text-top;" />Upper
Yosemite Falls/strong> is 1,430 ft and are among the twenty highest
waterfalls in the world. /p>
<p><img src="hangingrock_sm.jpg" alt="Hanging Rock" width="100"
height="75" style="vertical-align:baseline;" />Hanging
Rock/strong>, off Glacier Point, used to be a popular spot for people
to, well, hang from. Crazy people./p>
</body>
</html>
```

FIGURE 8.15 Showing the vertical image alignment options used in Listing 8.4.

![](bbox=[0.31, 0.6, 0.84, 0.93])