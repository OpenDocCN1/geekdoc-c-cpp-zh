
indicates that the text within the paragraph started by this tag should use the Jenkins v2.0 font (unless a child element specifies a different font). Some font family names must be quoted and/or special characters contained in the names must be escaped; for simplicity, I recommend that you always quote font family names. Either single or double quotes can be used, which is especially convenient when the declaration appears within a style attribute as shown.

Most end-user computers contain files describing a variety of font families. However, there is no guarantee that a font file that you would like to display in an HTML document you are authoring will be available on all of the client machines viewing your document. Although IE6 has a mechanism for downloading fonts from the Web for use within an HTML document, this facility is not included in the current version of CSS 2.1 [W3C-CSS-2.1]. Instead, a recommended mechanism for specifying a font family in CSS is to use a comma-separated list of font families as the value of the font-family property, such as

```
font-family:"Edwardian Script ITC","French Script MT",cursive
```

The browser will attempt to use the first family specified (Edwardian Script ITC in this example), but if that family is not available on the browser's system, then the browser will proceed through the list until it finds a family that is available. The last element in the list (cursive in this example) should be the name of a <generic> font family. The generic font families defined by CSS are listed in Table 3.3. Unlike normal font family names, the names of generic families are CSS keywords and therefore must not be quoted within a font-family declaration.

The browser will attempt to associate a reasonable font family available on the user's system with each generic name. In Mozilla 1.4, the user can specify the actual font family associated with each generic family through a preference setting as illustrated in Figure 3.13.

### TABLE 3.3 CSS Generic Font Families

| Font Family | Description |
| :--- | :--- |
| serif | A serif is a short, decorative line at the end of a stroke of a letter. There are three serifs at the top of the W in Figure 3.12, for example. Most glyphs in a serif font family will have serifs, and such a family is typically proportionately spaced (different glyphs occupy different widths). |
| sans-serif | Usually proportionately spaced, but glyphs lack serifs, so they don't look as fancy as serif fonts. |
| cursive | Looks more like cursive handwriting than like printing. |
| fantasy | Glyphs are still recognizable as characters, but are nontraditional. |
| monospace | All glyphs have the same width. Since monospace fonts are often used in editors when programming, these font families are frequently used to display program code or other computer data. |

![](img/c6d57da9075e1512a2e36abf96b9b0f2_159_0.png)

FIGURE 3.13 Example of associations of actual with generic font families in Mozilla.

## 3.6.2 Length Specifications in CSS

Font size is one of the key features used to distinguish between individual fonts within a font family. In CSS, the size of a font is specified using the font-size property. One type of value that can be assigned to font-size is a CSS length. In fact, CSS lengths can be assigned to many CSS properties, not just font-size. Therefore, we will cover length specification separately in this section before moving on to how to specify font properties such as size in CSS.

In CSS, a length value is represented either by the number 0 or by a number followed by one of the unit identifiers given in Table 3.4. Some example declarations involving length values are:

```
font-size:0.25in
font-size:12pt
font-size:15px
```

### TABLE 3.4 CSS Length Unit Identifiers

| Identifier | Meaning |
| :--- | :--- |
| in | Inch |
| cm | Centimeter |
| mm | Millimeter |
| pt | Point: 1/72 inch |
| pc | Pica: 12 points |
| px | Pixel: typically 1/96 inch (see text) |
| em | Em: reference font size (see text) |
| ex | Ex: roughly the height of the lowercase "x" character in the reference font (see text) |

The first six units in Table 3.4 are, in practice, all related to one another by multiplicative scale factors. In particular, both Mozilla 1.4 and IE6 appear to maintain the relationships 1 in. = 2.54 cm = 25.4 mm = 72 pt = 6 pc = 96 px both on screen and when printing a document. Both also appear to use pixels to define all of the other units when displaying a document on a monitor. For example, if your monitor resolution is set to 1024 by 768 pixels and you specify a horizontal length of 1024px, then this length will roughly correspond to the width of the monitor’s display area. The display area will also be treated as if it were 1024/96 ≈ 10.7 in. across, regardless of its true physical width. Thus, the units in, cm, mm, pt, and pc are all only approximations on screen, and depending on the resolution may be off by 50% or more (all by the same factor). When printing, however, it appears that both browsers define px as 1/96 in. (or close to it) and define the other units accordingly.

Note that, despite the imprecisions, lengths defined using the first five units in Table 3.4 are absolute lengths in the sense defined earlier: they do not depend on other style property values. Such units are referred to as *absolute units*. The other three units are *relative units*. Technically, CSS defines px as a relative unit, since its physical value should depend on the medium displaying the document. However, as indicated, in practice it seems to be treated by typical browsers as an absolute unit. We’ll see why em and ex are relative units in a moment.

Before defining the em and ex units formally, it will be helpful to understand several details about fonts. First, all character cells within a given font have the same height. However, generally speaking, this height is not exactly the same as the computed or even the actual value of the CSS font-size property. For example, in Figure 3.12, a single font-size value—72 pt—applies to all of the characters, yet obviously the character cells vary somewhat in height. Thus a combination of the font family and the font-size property determines the actual height of character cells. The font-size computed value is known as the *em height*; for most font families, the cell height is 10–20% greater than the em height.

Another feature that the font defines is the baseline height. The *baseline height* is the distance from the bottom of a character cell to an imaginary line known as the *baseline*, which is the line that characters appear to rest on. As shown in Figure 3.12, when a single line of text contains characters from different fonts, the characters are by default aligned

![](img/c6d57da9075e1512a2e36abf96b9b0f2_161_0.png)

FIGURE 3.14 Some features and quantities defined by a font.

vertically by aligning their baselines. Thus, although we can see from the figure that the characters cells do not align vertically, the character glyphs themselves appear to all be written on a single horizontal line.

Yet another quantity defined by each font is the *ex height*. This quantity should be thought of as the font designer's definition of the height (above the baseline) of lowercase letters such as "x". Figure 3.14 illustrates this quantity and several other font features.

Now we can define the em and ex units. First, as noted in Table 3.4, these units are defined relative to a reference font (and are therefore relative units). With one exception explained in the paragraph after next, the reference font is just the font of the element to which the relative applies. So, for example, in the markup

```
<p style="width:20em">
```

the reference font is the font that applies (via a style rule or inheritance) to the p element.

Once the reference font is known, 1 em is simply the em height of the font, that is, the computed value of the font-size property of the reference font. So, continuing our example, if the computed value of the p element's font-size property is 0.25 in, then the computed value for its width property will be 5 in. Similarly, 1 ex is the ex height of the reference font.

The one exception when determining the reference font for these reference units is when one of them is used in a font-size declaration. In this case, the reference font is the font of the parent of the element to which the declaration applies. So in the markup

```
<div id="d1" style="font-size:12pt">
<div id="d2" style="font-size:2em">
```

the reference font for the div with id attribute value d2 will be d1's font. Since the computed font-size for d1 will be 12 pt (because absolute units are used), the computed font-size for d2 will be 24 pt.

Now we are ready to more fully describe font-size and several other font properties.
