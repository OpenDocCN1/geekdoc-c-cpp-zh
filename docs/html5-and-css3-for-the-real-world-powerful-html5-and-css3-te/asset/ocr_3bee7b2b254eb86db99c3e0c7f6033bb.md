```
FALLBACK:
media/ images/ford-plane-still.png
/ offline.html
```

Of course, this is redundant since, as you know from Chapter 5, the HTML5 video element already includes a fallback image to be displayed in the event the video doesn't load.

For some more practice with this concept, let's add another fallback. In the event that none of our pages load, it would be nice to define a fallback file that tells you the site is offline. We can create a simple offline.html file:

```
<!DOCTYPE html>
<html lang="en" manifest="/herald.appcache">
<head>
<meta charset="utf-8">
<title>You are offline!</title>
<link rel="stylesheet" href="css/styles.css?v=1.0" />
</head>
<body>
<h1>Sorry, we are now offline!</h1>
</body>
</html>
```

In the fallback section of our cache manifest, we can now specify /, which will match any page on the site. If any page fails to load or is not in the application cache, it will fall back to the offline.html page:

```
FALLBACK:
media/ images/video-fallback.jpg
/ offline.html
```

> **Safari 5**
> 
> There is a bug in Safari 5 where media files such as .mp3 and .mp4 won't load from the offline application cache.