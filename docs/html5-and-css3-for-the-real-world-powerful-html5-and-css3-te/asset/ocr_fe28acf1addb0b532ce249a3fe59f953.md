```
`<source src="example.mp4" type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"' >
<source src="example.webm" type='video/webm; codecs="vp8, vorbis"' >
<source src="example.ogv" type='video/ogg; codecs="theora, vorbis"' >`
```

You'll notice that the syntax for the type attribute has been slightly modified to accommodate the container and codec values. The double quotes surrounding the values have changed to single quotes, and another set of nested double quotes is included specifically for the codecs.

This can be a tad confusing at first glance, but in most cases you'll just be copying and pasting those values once you have a set method for encoding the videos (which we'll touch on later in this chapter). The important point is that you define the correct values for the specified file to ensure that the browser can determine which (if any) file it can play.

> **Which formats do you need?**
> 
> Depending on your website's target audience, you may not require three source elements for full browser support. Support for video and audio codecs and containers is excellent, and you might only need one or two combinations. To help you decide which formats to use, be sure to check out the latest browser support info on Can I use.1

# Source Order

The three source elements are placed as children of the video element, and the browser being used to render the HTML will choose whichever container/codec format it recognizes—downloading only the resources it needs and ignoring the others. With our three file formats declared, our code will now look like this:

```
`<video width="375" height="280" poster="teaser.jpg" audio="muted">
<source src="example.mp4" type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"' >
<source src="example.webm" type='video/webm; codecs="vp8,
vorbis"'>`
```