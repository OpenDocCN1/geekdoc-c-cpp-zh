animations in other browsers. Table 4.5 shows the version of each browser that supports CSS animation.

# Table 4.5 CSS Animation Device and Browser Support

| Android | 2.3+ |
| Chrome | 13.0+ |
| Firefox | 5.0+ |
| Internet Explorer | - |
| IOS Safari | 4.0+ |
| Opera | - |
| Safari | 5.0+ |

For a basic example, you will make an image move from the left side of the screen to the right and rotate it as it is moving. It's a bit pointless showing a screenshot of this, so open Chrome, Firefox, or Safari and give the code in Listing 4.17 a go.

# Listing 4.17 CSS Animation

```
/* CSS */

div {
 float: left;
 height: 100px;
 position: relative;
 width: 100px;
 }

 img {
 position: absolute;
 -webkit-animation-name: moveIt;
 -webkit-animation-duration: 5s;
 -webkit-animation-iteration-count: infinite;
 -webkit-animation-timing-function: linear;
 -moz-animation-name: moveIt;
 -moz-animation-duration: 5s;
 -moz-animation-iteration-count: infinite;
 -moz-animation-timing-function: linear;
 animation-name: moveIt;
 animation-duration: 5s;
 animation-iteration-count: infinite;
 animation-timing-function: linear;
 }
```