announced that support for the H.264 codec would be dropped and instead Google would support the webM video codec. This book will not get into all the details of this decision, but there are various theories about why Google made this decision. It is worth mentioning that YouTube (owned by Google) will continue to convert videos to H.264 format, but it might convert all videos to webM, and at this stage there is no word what Android (also owned by Google) devices will do regarding the H.264 format. Mobile video is large and is only going to get bigger, so we strongly suggest keeping an eye on this topic.

As you can tell, with so many browsers and devices and with such politics going on, codecs are a big challenge. The effects of Google’s decision could be far-reaching, but we do not really know how far yet. And we do not know how Internet Explorer 9 is going to handle all this, so there is a lot for you to think about and keep up-to-date with.

Do not let these codec issues put you off, though, because there is still plenty you can do with HTML5 video.

> OK, so you have heard about the different formats, but how do you create them? Well, the popular video software packages currently do not export to either Ogg or webM but will export to A .264 file. The iPhone exports a .mov file, and most digital cameras will export to .mov or .avi files. There is various software available to convert your videos, including Firefogg, a Firefox extension that encodes Ogg video, or Handbrake for encoding H.264 video. But we suggest using MiroVideoConverter (http://mirovideoconverter.com), an easy-to-use, and free, bit of software that converts to several different video types.

# INTERMEDIATE RECIPE: Enabling Video for All Browsers

As we mentioned in the first recipe of this chapter, the simplest use of the video element is with the following markup:

```
<video src="myMovie.mp4"></video>
```

Because of browser and codec issues, you have to provide different formats of video within the one video element, which is done using multiple source elements.

To get your video working in the latest versions of the key browsers, you need to specify a file in .mp4 format and in .webm or .ogv format, which is what you are doing in Listing 7.2.

# Listing 7.2. Using the Source Element to Display Different Video Formats

```
<video width="640" height="480" controls>
<source src="video.mp4" type="video/mp4" />
<source src="video.webm" type="video/webm" />
<source src="video.ogv" type="video/ogg" />
</video>
```