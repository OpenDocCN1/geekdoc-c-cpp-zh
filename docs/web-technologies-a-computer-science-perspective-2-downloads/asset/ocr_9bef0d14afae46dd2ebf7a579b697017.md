# ## 3.7.2 Box Model Shorthand Properties

CSS2 defines a number of shorthand properties related to the box model. For example, the declaration

```
```
padding: 30px;
```
```

is shorthand for four declarations:

```
```
padding-top: 30px;
padding-right: 30px;
padding-bottom: 30px;
padding-left: 30px;
```
```

Table 3.9 lists a number of such shorthand properties as well as the properties already covered and gives for each property its allowable values. None of the properties in this table is inherited.

The auto value that can be used when setting margin widths has a meaning that depends on its context, so we will defer discussing it to the appropriate later sections. I'll try to answer other questions you may have about Table 3.9 here.

First, notice that five of the properties in Table 3.9 (padding, border-width, border-color, border-style, and margin) take from one to four space-separated values. Each of these properties is a shorthand for specifying values for the four

| Property | Values |
|---|---|
| padding-{top,right,bottom,left} | CSS length (Section 3.6.2). |
| padding | One to four length values (see text). |
| border-{top,right,bottom,left}-width | thin, medium (initial value), thick, or a length. |
| border-width | One to four border-* -width values. |
| border-{top,right,bottom,left}-color | Color value. Initial value is value of element's color property. |
| border-color | transparent or one to four border-* -color values. |
| border-{top,right,bottom,left}-style | none (initial value), hidden, dotted, dashed, solid, double, groove, ridge, inset, outset. |
| border-style | One to four border-* -style values. |
| border-{top,right,bottom,left} | One to three values (in any order) for border-* -width, border-* -color, and border-* -style. Initial values are used for any unspecified values. |
| border | One to three values; equivalent to specifying given values for each of border-top, border-right, border-bottom, and border-left. |
| margin-{top,right,bottom,left} | auto (see text) or length. |
| margin | One to four margin-* values. |