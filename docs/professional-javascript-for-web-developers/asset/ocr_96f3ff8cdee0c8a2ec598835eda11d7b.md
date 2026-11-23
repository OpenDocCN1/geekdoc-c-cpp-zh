```
<!-- embed a video -->
<video id="myVideo">
<source src="conference.webm" type="video/webm; codecs="vp8, vorbis">
<source src="conference.ogv" type="video/ogg; codecs="theora, vorbis">
<source src="conference.mp4">
Video player not available.
</video>
```

```
<!-- embed an audio file -->
<audio id="myAudio">
<source src="song.ogg" type="audio/ogg">
<source src="song.mp3" type="audio/mpeg">
Audio player not available.
</audio>
```

It's beyond the scope of this book to discuss the various codecs used with video and audio, but suffice to say that browsers support a varying range of codecs, so multiple source files are typically required. The media elements are supported for Internet Explorer 9+, Firefox 3.5+, Safari 4+, Opera 10.5+, Chrome, Safari for iOS, and WebKit for Android.

# Properties

The <video> and <audio> elements provide robust JavaScript interfaces. There are numerous properties shared by both elements that can be evaluated to determine the current state of the media, as described in the following table.

| PROPERTY NAME | DATA TYPE | DESCRIPTION |
|---|---|---|
| autoplay | Boolean | Gets or sets the autoplay flag. |
| buffered | TimeRanges | An object indicating the buffered time ranges that have already been downloaded. |
| bufferedBytes | ByteRanges | An object indicating the buffered byte ranges that have already been downloaded. |
| bufferingRate | Integer | The average number of bits per second received from the download. |
| bufferingThrottled | Boolean | Indicates if the buffering has been throttled by the browser. |
| controls | Boolean | Gets or sets the controls attribute, which displays or hides the browser's built-in controls. |
| currentLoop | Integer | The number of loops that the media has played. |
| currentSrc | String | The URL for the currently playing media. |
| currentTime | Float | The number of seconds that have been played. |