# Chapter 19
Acceleration Algorithms

> "Now here, you see, it takes all the running you can do to keep
> in the same place. If you want to get somewhere else, you
> must run at least twice as fast as that!"
> —Lewis Carroll

One of the great myths concerning computers is that one day we will have enough
processing power. Even in a relatively simple application such as word processing, we
find that additional power can be applied to all sorts of features, such as on-the-fly
spell and grammar checking, antialiased text display, and dictation.

In real-time rendering, we have at least four performance goals: more frames per
second, higher resolution and sampling rates, more realistic materials and lighting,
and increased geometrical complexity. A speed of 60–90 frames per second is generally
considered fast enough. Even with motion blurring, which can lower the frame rate
needed for image quality, a fast rate is still needed to minimize latency when interacting
with a scene [1849].

Today, we have 4k displays with 3840×2160 resolution; 8k displays with 7680×4320
resolution exist, but are not common yet. A 4k display typically has around 140–150
dots per inch (DPI), sometimes called pixels per inch (PPI). Mobile phone displays
have values ranging on up to around 400 DPI. A resolution of 1200 DPI, 64 times the
number of pixels of a 4k display, is offered by many printer companies today. Even
with a limit on screen resolution, antialiasing increases the number of samples needed
for generating high-quality images. As discussed in Section 23.6, the number of bits
per color channel can also be increased, which drives the need for higher-precision
(and therefore more costly) computations.

As previous chapters have shown, describing and evaluating an object’s material
can be computationally complex. Modeling the interplay of light and surface can soak
up an arbitrarily high amount of computing power. This is true because an image
should ultimately be formed by the contributions of light traveling down a limitless
number of paths from an illumination source to the eye.

Frame rate, resolution, and shading can always be made more complex, but there
is some sense of diminishing returns to increasing any of these. However, there is no