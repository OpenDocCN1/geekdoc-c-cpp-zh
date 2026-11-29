for the user to play it, supply an attribute named controls on your target. Set the attribute's value to "controls" to indicate that you do want the controls to appear. (HTML uses that style for attributes that are like on/off switches or Boolean true/false values.) Example 2.35 demonstrates an audio tag with controls showing. In this example, the file wazzup.wav would need to be located in the same folder as the web page on the given web server (or we could supply an absolute URL instead).

```
<audio src="wazzup.wav" controls="controls"></audio>
```

![](bbox=[0.04, 0.16, 0.45, 0.19])

# Example 2.35 Embedding a sound clip with the audio tag

If you want the clip to silently play in the background repeatedly without any visible appearance (such as an MP3 song of background music), consider enabling the autoplay and loop attributes shown in Table 2.7. As with the controls attribute, these attributes are flags that you enable by setting them equal to themselves, such as loop="loop".

| Name | Value | Description |
|---|---|---|
| autoplay | "autoplay" | causes clip to start playing immediately, without pressing Play |
| controls | "controls" | causes play/pause/stop/etc. controls to be shown |
| loop | "loop" | causes the clip to start over and play again when finished |
| src | URL | location of multimedia file to embed |

# Table 2.7 Attributes common to the audio and video tags

| Name | Value | Description |
|---|---|---|
| width | # or % | width of a video (as pixels or percentage of window) |
| height | # or % | height of a video (as pixels or percentage of window) |
| muted | "muted" | whether video's sound should be initially silent |

# Table 2.8 Attributes for the video tag

The video tag is similar to audio, except that you probably want to supply a width and height attribute to indicate the size in pixels of the video. There are some additional attributes listed in Table 2.8 that can be used on the video tag, such as muted; the video tag is also able to use all of the same attributes as the audio tag, such as loop or autoplay. Example 2.36 shows a simple test video.

```
<video src="test.ogg" width="320" height="140" controls="controls"></video>
```

![](bbox=[0.04, 0.77, 0.45, 0.89])

# Example 2.36 Embedding a video with the video tag