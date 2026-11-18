# Adding Fallback Content for Older Browsers

After the source elements, you can write additional code for browsers that cannot play audio natively: primarily, we are talking about Internet Explorer 6, 7, and 8. Like video, there are a couple of options. You can host the audio file on a site such as http://soundcloud.com and use its embed code to serve the audio, or you can use Flash Player to deliver the audio content to less capable browsers. In Listing 8.3, we are using JW Player, a very popular and customizable multimedia player, but there are many more available to choose from, or you could make one yourself.

# Listing 8.3 Using JW Player

```
<script type="text/javascript" src="swfobject.js"></script>
<div id="mediaplayer"></div>
<script>
var so = new SWFObject('player.swf','playerID','480','24','9');
so.addParam('allowfullscreen','true');
so.addParam('allowscriptaccess','always');
so.addVariable('file','music.mp3');
so.write('mediaplayer');
</script>
```

Only older browsers download the swfobject.swf and player.swf files and play the audio file in Flash Player.

Listing 8.4 puts it all together. This code provides audio in all the main browsers, either using the native audio element or, when necessary, using a Flash Player fallback.

# Listing 8.4 Cross-Browser Audio

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>8_4 Cross-Browser Audio</title>
</head>
<body>
<audio controls>
<source src="music.mp3" type="audio/mp3" />
<source src="music.ogg" type="audio/ogg" />
<script type="text/javascript" src="swfobject.js"></script>
<div id="mediaplayer"></div>
<script>
var so = new SWFObject('player.swf','playerID','480','24','9');
so.addParam('allowfullscreen','true');
so.addParam('allowscriptaccess','always');
so.addVariable('file','music.mp3');
so.write('mediaplayer');
</script>
```