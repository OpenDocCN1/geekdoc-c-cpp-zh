# 2.2.5 A Few Miscellaneous Elements

| Element | sup, sub | abbr |
|---|---|---|
| Description | Superscript, subscript (inline) | Abbreviation (inline) |
| Syntax | `<sup>content</sup>/<sub>content</sub>` | `<abbr title="long">short</abbr>` |

There are a few last inline elements we'd like to show that don't fit well into any other section. The sup and sub elements specify that their text should be in superscript (raised) or subscript (lowered) respectively, which is useful for mathematical and scientific equations.

The abbr element specifies an abbreviation. The abbrivated form becomes the content between the <abbr> and </abbr> tags, and the full form is placed in the opening tag as a title attribute. The abbreviation will appear with a dashed underline by default, and its full form will appear as a tooltip when the user hovers the mouse over the abbreviation.

Example 2.34 demonstrates the usage of all of these elements as well as their appearance in the browser when the user hovers the mouse over the abbreviation PEMDAS.

```
<p>
Don't forget to use the helpful acronym
<abbr title="Please Excuse My Dear Aunt Sally">PEMDAS</abbr>
to remember Java operator precedence!
</p>
```

```
<p>
The displacement of a body in motion is given by:
x<sub>t</sub> = v<sub>sub</sub>0<t<sub>sub</sub>t + .5at<sup>2</sup>
</p>
```

![](bbox=[0.056, 0.52, 0.65, 0.59])

Example 2.34 Abbreviations, subscript, and superscript

# 2.2.6 Audio and Video

| Element | audio | video |
|---|---|---|
| Description | Audio file playback (block) | Video file playback (block) |
| Syntax | `<audio src="URL" text </audio>` | `<video width="width" height="height" src="URL"> text </video>` |

HTML5 introduces two useful tags called audio and video to make it easier to embed an audio or video resource in your web page. (Prior to HTML5, such content was embedded using another tag called object that was much more cumbersome to use properly.) These tags work only in recent versions of web browsers that support HTML5 and have no effect if used in older browsers.

The audio tag embeds an audio clip stored in an external file, such as a WAV recording. Different browsers support different audio formats, but most browsers should support the most common audio file types such as WAV and MP3. If you want the clip to have a play button and progress bar