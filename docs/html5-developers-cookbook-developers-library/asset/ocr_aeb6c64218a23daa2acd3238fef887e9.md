# # HTML5 and Video Codecs

HTML5 video has met with great success, particularly with big video sites such as YouTube and Vimeo, in beginning to create HTML5 video content. However, HTML5 video has a big challenge to overcome: the issue of codecs.

If you have ever uploaded videos to YouTube, you might not have taken notice what file format you uploaded because YouTube accepts pretty much any video file format and converts the video for you. But in HTML5, you have, at the moment, three main codecs and video formats to consider (see Table 7.2).

In the early days of the HTML5 specification, it was intended that all browsers should support the Ogg Theora codec (Ogg Theora is the video codec; Ogg Vorbis is the audio codec). However, Apple and Nokia had issues with this, and so the codecs were removed from the specification, never to return and with no other codec suggestions in place.

Currently, Chrome and Firefox support Ogg Theora natively in the browser. Safari has native support for the H.264 codec only at the moment. The H.264 codec is also supported in Chrome and on the iPhone, the iPad, and Android (2.3) devices.

In May 2010, Google announced the development of another multimedia format, the webM (also known as VP8) project. This is an open source codec and was quickly supported by the Chrome, Firefox, and Opera browsers.

Internet Explorer 9 supports the H.264 codec natively and will support webM only via a separately installed codec, which is not ideal.

# # Why Should You Care About Codecs?

The codec issues are going to hanging around for some time to come. The biggest issue is with the H.264 codec. H.264, also known as MPEG-4, requires that vendors and users of the product, which is you if you host it on your site, are required to pay patent licensing royalties. In August 2010, it was announced that users would not be charged for using H.264 videos, but this has been disputed, and it is fair to say that things are not crystal clear when it comes to the licensing of this codec.

Ogg and webM, however, are both royalty-free, open sourced codecs and are considered to be the formats of the “open web”. Prior to January 2011, Chrome did have support for H.264, but in January 2011 Google turned the video battle up a notch and

| Codec | Android | Chrome | Firefox | Internet Explorer | IOS Safari | Opera | Safari |
|---|---|---|---|---|---|---|---|
| H.264 | 2.3 | 13+ | - | 9+ | 4+ | - | 5+ |
| Ogg Theora | - | 13+ | 5+ | - | - | 11+ | - |
| webM | - | 13+ | 5+ | * | - | 11+ | - |

* Via a plug-in: http://webmproject.org/ie/