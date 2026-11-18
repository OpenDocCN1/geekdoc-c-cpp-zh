You do not have to choose YouTube as a video host; you can host the file yourself and use your own Flash movie to play the video. You could make one yourself or use one of the many available on the Internet, such as the popular and customizable JW Player, as shown in Listing 7.5.

# Listing 7.5 Non-YouTube Fallback Video

```
<video width="640" height="480" controls> <!-- video for Safari and IE9. MP4
-->must be first for iPad -->
<source src="video.mp4" type="video/mp4" />

<!-- video for Chrome, Firefox and Opera -->
<source src="video.webm" type="video/webm" />
<source src="video.ogv" type="video/ogg" />

<!-- JW Player fallback for older, less-capable browsers -->
<script type="text/javascript" src="swfobject.js"></script>
<div id="mediaplayer"></div>
<script type="text/javascript">
var so = new SWFObject('player.swf','player','480','270','9');
so.addParam('allowfullscreen','true');
so.addParam('allowscriptaccess','always');
so.addVariable('file','video.mp4');
so.write('mediaplayer');
</script>
</video>
```

> Tip
> One issue that may crop up in your HTML5 video development is the issue of MIME types. When developing examples for this book, we ran into an issue getting the .ogv and .webm files to play in Firefox when uploaded to a web server. These videos played fine on our local machine, and when put on a web server (Apache), they ran fine in Opera and Chrome; however, the .ogv and .webm files did not play in Firefox. This is because Firefox needs to know the server supports the specific MIME type. Not all servers support these new video types yet, and to support them, you must make the appropriate configuration changes such as adding the following lines to your .htaccess or httpd.conf file, depending on your server platform:
> AddType video/mp4 .mp4
> AddType video/ogg .ogv
> AddType video/webm .webm

So, now you have the full code for offering video to all the main browsers and devices, but several additional new attributes are available.