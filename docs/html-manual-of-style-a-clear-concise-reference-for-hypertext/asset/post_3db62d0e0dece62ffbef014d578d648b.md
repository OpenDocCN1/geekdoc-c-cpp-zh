
## FORM AND CONTROL ELEMENTS

| Element | Description | Content Model | Attributes |
|---|---|---|---|
| form | Creates an area of the page containing fields for user input, grouping those fields for processing | flow | action, method, enctype |
| fieldset | Marks a section of a form with an optional caption | flow, legend | form, disabled |
| legend | Represents a caption for its containing fieldset element | phrasing | |
| label | Represents a label for a user input element or control | phrasing | form, for |
| input | Creates a user input field in a form element | empty | type, value, disabled, size, required, hidden, list |
| button | Creates a clickable button | phrasing | type, value, disabled |
| select | Creates either a drop menu for a single option choice or a scrolling, multiple-choice menu | option | multiple, size, disabled |
| option | Provides one choice of its parent select element | text | label, value, disabled, selected |
| optgroup | Groups option elements with a common label | option | |
| textarea | Provides a multiline text input field | text | rows, cols, required, disabled, readonly |
| datalist* | Provides for setting defaults for other input elements | option | |

| Element | Description | Content Model | Attributes |
|---|---|---|---|
| keygen* | Marks an RSA encryption key pair | empty | keytype, challenge, disabled |
| output* | Marks the output of a calculation in a form | phrasing | for, form, name |
| progress* | Creates a widget that displays the progress of a task or process | phrasing | value, max, form |
| meter* | Creates a widget that displays a value within a known range | phrasing | value, min, max, low, high, optimum |

## LEGACY ELEMENTS

| Element | Description | Content Model | Attributes |
|---|---|---|---|
| big | Indicates text that should be rendered bigger than normal text | phrasing | |
| font | Provides typographic styles | flow | face, size, color |
| blink | Animates content, making it appear and disappear | phrasing | |
| center | Centers the content within the containing element | flow | |
| frameset | Groups a set of window frames, each containing a separate document | frame | |
| frame | Defines a document window that is part of a browser frameset | empty | src, rows, cols |
| noframes | Provides an alternative document definition for user agents that do not recognize framesets | body content |

## LEGACY ELEMENTS (continued)

| Element | Description | Content Model | Attributes |
|---|---|---|---|
| applet | Provides a container for the execution of a Java applet | flow | code, codebase, width, height |
| dir | Marks a directory listing | li | |
| strike | Marks text that has been deleted | text, phrasing | |

## APPENDIX B: CSS PROPERTIES

The tables in this appendix summarize the CSS properties that can be used to style HTML elements. For each CSS property, the possible values it can be assigned, the default or initial values given to applicable elements, and whether the property’s value is inherited by child elements are shown. The tables are separated to indicate groups of complementary properties.

A default value of “ua-dependent” indicates that the value depends on the user agent or browser.

An asterisk (*) next to the property’s name indicates that it is a new CSS3 property and may not be supported on all browsers.

## EXPLANATION OF VALUES

| Value Type | Description |
| :--- | :--- |
| `<angle>` | A positive or negative number between 0 and 360, immediately followed by deg or rad |
| `<color>` | A color name or #xxx or #xxxxxx or rgb(r, n, n), where x is a hexadecimal digit (0 to 9, a, b, c, d, e, f) and n is an integer between 0 and 255 or a percentage |
| `<integer>` | A number without a decimal fraction, including 0, possibly negative |

## EXPLANATION OF VALUES (continued)

| Value Type | Description |
| --- | --- |
| <length> | A percentage or a number followed by one of px, em, en, pt, in, mm, cm |
| <name> | An alphanumeric string representing a known object |
| <number> | A real number, possibly negative, with or without a decimal fraction |
| <percentage> | A number between 0 and 100 followed immediately by the percent sign (%) |
| <position> | A pair of numbers indicating x- and y-coordinates |
| <rational> | A number between 0 and 1 |
| <rectangle> | A pair of positions indicating the upper-left and lower-right corners of a rectangle |
| <string> | A character string, possibly empty |
| <time> | A number immediately followed by s (seconds) or ms (milliseconds) |
| <url> | url followed by a string that represents a valid URL in parentheses, such as url(string) |

## CSS PROPERTIES

| Property | Values | Default | Inherited |
| --- | --- | --- | --- |
| alignment-adjust | auto \| baseline \| before-edge \| text-before-edge \| middle \| central \| after-edge \| text-after-edge \| ideographic \| alphabetic \| hanging \| mathematical \| <percentage> \| <length> | auto | no |

| Property | Values | Default | Inherited |
|---|---|---|---|
| alignment-baseline | baseline \| use-script \| before-edge \| text-before-edge \| after-edge \| text-after-edge \| central \| middle \| ideographic \| alphabetic \| hanging \| mathematical | baseline | no |

| Property | Values | Default | Inherited |
|---|---|---|---|
| animation | animation shorthand notation | | no |
| animation-delay | <time> | 0 | no |
| animation-direction | normal \| alternate | normal | no |
| animation-duration | <time> | 0 | no |
| animation-iteration-count | infinite \| <integer> | 1 | no |
| animation-name | none \| IDENT | none | no |
| animation-play-state | running \| paused | running | no |
| animation-timing-function | ease \| linear \| ease-in \| ease-out \| ease-in-out \| cubic-bezier | ease | no |

| Property | Values | Default | Inherited |
|---|---|---|---|
| appearance | normal \| <element-name> \| inherit | normal | no |

| Property | Values | Default | Inherited |
|---|---|---|---|
| background | background shorthand notation | | no |

## CSS PROPERTIES (continued)

| Property | Values | Default | Inherited |
| :--- | :--- | :--- | :--- |
| background-attachment | scroll \| fixed \| local | scroll | no |
| background-break | bounding-box \| each-box \| continuous | continuous | no |
| background-clip | border-box \| padding-box | border-box | no |
| background-color | <color> | transparent | no |
| background-image | <url> \| none | none | no |
| background-origin | border-box \| padding-box \| content-box | padding-box | no |
| background-position | <percentage> \| <length> \| left \| center \| right \| top \| bottom | 0% 0% | no |
| background-repeat | repeat \| repeat-x \| repeat-y \| no-repeat \| space \| round | repeat | no |
| background-size | <length> \| <percentage> \| auto | auto | no |
| baseline-shift | baseline \| sub \| super \| <length> \| <percentage> | baseline | no |
| binding | none \| <url> | none | no |
| bookmark-label | content \| <name> \| <string> | content | no |
| bookmark-level | none \| <integer> | none | no |
| bookmark-target | self \| <url> \| <name> | self | no |

| Property | Values | Default | Inherited |
| :--- | :--- | :--- | :--- |
| border | border shorthand notation | | no |
| border-bottom | border-bottom shorthand notation | | no |
| border-bottom-color | <color> | current color | no |
| border-bottom-left-radius | <length> \| <percentage> | 0 | no |
| border-bottom-right-radius | <length> \| <percentage> | 0 | no |
| border-bottom-style | none \| hidden \| dotted \| dashed \| solid \| double \| groove \| ridge \| inset \| outset | none | no |
| border-bottom-width | <length> \| thin \| medium \| thick | medium | no |
| border-collapse | collapse \| separate \| inherit | separate | no |
| border-color | border-color shorthand notation | | no |
| border-image | <url> \| none | none | no |
| border-left | border-left shorthand notation | | no |
| border-left-color | <color> | current color | no |
| border-left-style | none \| hidden \| dotted \| dashed \| solid \| double \| groove \| ridge \| inset \| outset | none | no |
| border-left-width | <length> \| thin \| medium \| thick | medium | no |
| border-length | <length> \| <percentage> | auto | no |
| border-radius | <length> \| <percentage> | 0 | no |
