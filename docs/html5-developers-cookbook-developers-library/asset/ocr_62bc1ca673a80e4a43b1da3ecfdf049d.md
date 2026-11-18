# The loop Attribute

If the video has a loop attribute, then when the video finishes playing, it will loop back to the start and play again. It is a Boolean attribute, so it is either on or off. All the main browsers support this, except, strangely, the current beta versions of Firefox 4.

# The autoplay Attribute

A Boolean attribute, autoplay will force the browser to start downloading and playing the video when the page loads. For example, YouTube does this, and video advertisements often start playing automatically. There are accessibility and usability concerns about videos playing automatically, not to mention how annoying it can be, but the reason this is in the specification is because you now have a standard way of doing it if you really needed. You do not have to resort to various JavaScript hacks to achieve the effect. Note that there are already various browser extensions available to download that disable autoplay.

> **Note**
> The autoplay and preload attributes have been deliberately disabled in the iOS. This is because of potential costs and loading speed issues to the user. No data is downloaded until the user manually chooses to start the video. There are some techniques, well, hacks, to get around this. But because they are unofficial methods, they should not be used and are not covered in this book.

# The controls Attribute

The controls attribute adds default browser-specific controls to your video, which include a Play/Pause button, seek bar, duration/time-played information, and volume controls.

The attribute is a Boolean attribute, so you either include the attribute or not. The following is an example:

```
<video height="300" width="300" controls>
</video>
```

If it is not included, then the first frame of the video or the poster will display. The user will have to right-click the video and choose from the list of options. So, it is better to provide controls with the controls attribute. You can use your own custom controls if you want, and we will talk about that later in this chapter. Figure 7.2 shows the default controls in the major browsers.

> **Note**
> Strangely, in Firefox, if you do not have JavaScript enabled, then the controls do not appear. Other browsers, correctly, have the controls without JavaScript.