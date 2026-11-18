```
```
</audio>
<p>Download the audio file: <a href="music.mp3">MP3 file, 3MB</a>: <a
href="music.ogg">Ogg file, 3MB</a></p>
</body>
</html>
```
```

# # New Audio Attributes

Several new attributes are available for the audio element, which you will learn about now.

# ## The src Attribute

Listing 8.1 earlier in the start of the chapter shows a basic example of the audio element, and it contains a src attribute. But using src means you are limited to one audio file, and because of the codec and browser issues, it makes it pretty useless for the time being. But ideally one day it will be all you need. Instead of using src, consider choosing the source element within audio, as used in Listing 8.4, so you can then make the audio work across the browsers.

# ## The preload Attribute

If you have a relatively large audio file on the page or you are confident the user is going to want to listen to the audio you have embedded, then you can get the browser to start downloading the file when the page loads. The preload attribute has three possible values:

```
```
preload="auto":
```
```

auto, or you can just put preload, tells the browser to download the audio file when the page loads.

```
```
preload="none":
```
```

preload="none" tells the browsers not to download the audio. Only when the user starts the audio will it start to download. At the moment, though, only Firefox 4 seems to support this.

```
```
preload="metadata"*
```
```

The metadata attribute retrieves information (metadata) about the audio track, including audio duration, the first frame, and the track list. It should not download the audio itself until the user starts it.

# ## The loop Attribute

If audio has a loop attribute, then when the audio finishes playing, it will loop back to the start and play again. It is a boolean attribute, so it is either on or off. All the main browsers support this, except, strangely, Firefox 4.