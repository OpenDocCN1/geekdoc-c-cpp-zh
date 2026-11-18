
### League Gothic

Figure 9.1. League Gothic

### ACKNOWLEDGEMENT

Figure 9.2. Acknowledgement Medium

We'll now look at how we can embed these fonts and use them to power any of the text on our site, just as if they were installed on our users' machines. While including multiple fonts may improve a site's appearance, it's important that your typography choices don't decimate your site's performance.

## Implementing @font-face

@font-face is one of several CSS at-rules, like @media, @import, @page, and the one we've just seen, @keyframes.

At-rules are ways of encapsulating several rules together in a declaration to serve as instructions to the browser's CSS processor. We saw the @keyframes at-rule in the previous chapter. The @font-face at-rule allows us to specify custom fonts that we can then include with the font-family property in other declaration blocks.

To include fonts using @font-face, you have to:

- 1. load the font file onto your servers in a variety of formats required by all the different browsers
- 2. name, describe, and link to that font in an @font-face rule
- 3. include the font's name in a font-family property value in your CSS, just as you would for system fonts

You already know how to upload a file onto a server, so we'll discuss the details of the various file types in the next section. For now, we'll focus on the second and third steps so that you can become familiar with the syntax of @font-face.

Here are the rules that go into an @font-face block:

```css
@font-face {
    font-family: 'FontName';
    src: source;
    font-weight: weight;
    font-style: style;
    unicode-range: characters;
}
```

The font-family and src properties are required. The font-weight, font-style, and unicode-range are optional.

You need to include a separate @font-face at-rule for every font you include in your site. You'll also have to include a separate at-rule for each variation of the font: regular, thin, thick, italic, black, and so on. The HTML5 Herald will require two imported fonts, so we'll include two @font-face blocks:

```css
@font-face {
    ...
}

@font-face {
    ...
}
```

The font-family declaration part of the @font-face at-rule declaration is slightly different from the font-family property with which you are already familiar. In this case, we're declaring a name for our font, rather than assigning a font with a given name to an element. The font name can be anything you like—it's only a reference to a font file, so it need not even correspond to the name of the font. Of course, it makes sense to use the font's name, or an abbreviated version of it, to keep your CSS readable and maintainable. Whatever you decide to name your font, it's best to settle on a convention and stick to it for all your fonts. For our two fonts, we'll use camel case:

```css
@font-face {
    font-family: 'LeagueGothic';
}
```

```css
@font-face {
  font-family: 'AcknowledgementMedium';
}
```

### Declaring Font Sources

Now that we have a skeleton laid out for our @font-face rules and given each of them a name, it's time to link them up to the actual font files.

There are several different font formats, including EOT, OTF, TTF, WOFF, WOFF2, among others. EOT (Embedded Open Type) font is a proprietary format for Internet Explorer and the only file type understood by IE4 through IE8. TTF (TrueType Font) is an outline font that is the most common format for fonts on the Mac OS and Microsoft Windows operating systems. OTF (OpenType Font) is a scalable font built on TTF, with the same basic structure but added data structures for prescribing typographic behavior. The W3C recommendation is WOFF (Web Open Font Format), which is essentially an OpenType or TrueType font format with compression and additional metadata. The goal for WOFF was to improve performance, by minimizing the bandwidth needed to send the font file to the client. WOFF2 is the second W3C spec, improving compression and therefore performance.

The src property can take several formats. Additionally, you can declare more than one comma-separated source as the value of the source property.

Let's add some formats to our League Gothic declaration:

```css
@font-face {
  font-family: 'LeagueGothicRegular';
  src: url('../fonts/League_Gothic-webfont.eot?#iefix')
       format('embedded-opentype'),
       url('../fonts/League_Gothic-webfont.woff2') format('woff2'),
       url('../fonts/League_Gothic-webfont.woff') format('woff'),
       url('../fonts/League_Gothic-webfont.ttf') format('truetype');
}
```

There are four font sources listed in this code block. If the browser fails to locate or recognize the first source, it will try for the next one, and so on, until it either finds a source it supports (at which point it stops looking) or runs out of options.

The first declaration is the EOT font declaration for older versions of Internet Explorer.

Then we define WOFF2, which has the best compression but is yet to be well supported; then WOFF, which is a better-supported Web Open Font Format. We then declare the TTF (TrueType Font) and OTF (OpenType Font) fallback formats. We used to include an SVG (Scalable Vector Graphics) font file for the original iPhones. This format is being deprecated, but continues to be supported.

WOFF is supported in all newer browsers, so we could have simply included a single WOFF file; however, we have a new format in WOFF2, similar to WOFF but with better web font compression (leading to faster loading), and we still want to ensure some support for older Android browsers.

Here's a table showing current browser support for the various font formats.

### Table 9.1. Browser support for font formats

| | IE | Safari | Chrome | Firefox | Opera | iOS | Android |
|---|---|---|---|---|---|---|---|
| @font-face | 6 | 3.2 | 4 | 3.5 | 10 | 3.2 | 2.1 |
| WOFF | 9 | 5.1 | 5 | 3.6 | 11.1 | 5.1 | 4.4 |
| WOFF2 | | | 36 | 35 | 23 | | 5^a |
| OTF | 9 | 3.1 | 4 | 3.5 | 10.1 | 4.3 | 2.2 |
| TTF | 9 | 3.1 | 4 | 3.5 | 10.1 | 4.3 | 2.2 |
| SVG | | 3.2 | 4-37^b | | 9.6 | 3.2 | 3.0 |
| EOT | 4 | | | | | | |

a Starting with Android 5.0, the WebView will be updated [http://developer.telerik.com/featured/android-5-0s-auto-updating-webview-means-mobile-apps/] so it will support WOFF2
b To be precise, “SVG fonts are no longer supported, except on Windows systems older than Windows 7. Note that while the feature works on those systems, it is considered deprecated.” [http://blog.chromium.org/2014/08/chrome-38-beta-new-primitives-for-next.html]

As you can see, WOFF is supported in all modern browsers. You may still want to provide fallbacks for older browsers, like we did with video in Chapter 5. Because of bandwidth issues, however, you may just want to include WOFF for newer browsers and EOT for IE8, and avoid forcing additional HTTP requests to older mobile devices. If a format hint is listed, browsers check to see if it is supported before downloading or advancing to the next format listed. If no format hint is included, the browser downloads to the resource. While we list WOFF 2.0 for browsers that support it, WOFF for the majority of browsers, TTF for Android 4.4 and below, and EOT for IE8 and earlier, as long as we provide the format hint, only the font file the browser will use will be downloaded.

Adding these extra font formats ensures support for all browsers, but unfortunately it can cause problems in versions of IE older than IE9. They see everything between the first url(' and the last ') as one URL, so will fail to load the font. Fortunately, adding a query string to the end of the EOT URL is a quick fix, so no choice needs to be made between supporting IE or supporting all other browsers. This tricks the browser into thinking that the rest of the src property is a continuation of that query string, so it goes looking for the correct URL and loads the font:

```css
@font-face {
 font-family: 'LeagueGothicRegular';
 src: url('../fonts/League_Gothic-webfont.eot?#iefix') format('embedded-opentype'),
 url('../fonts/League_Gothic-webfont.woff2') format('woff2'),
 url('../fonts/League_Gothic-webfont.woff') format('woff'),
 url('../fonts/League_Gothic-webfont.ttf') format('truetype');
}
```

### Font Property Descriptors

Font property descriptors—including font-style, font-variant, font-weight, and others—can optionally be added to define the characteristics of the font face, and are used to match styles to specific font faces. The values are the same as the equivalent CSS properties:

```css
@font-face {
 font-family: 'LeagueGothicRegular';
 src: url('../fonts/League_Gothic-webfont.eot?#iefix')
 format('embedded-opentype'),
 url('../fonts/League_Gothic-webfont.woff2') format('woff2'),
 url('../fonts/League_Gothic-webfont.woff') format('woff'),
 url('../fonts/League_Gothic-webfont.ttf') format('truetype');
}
```
