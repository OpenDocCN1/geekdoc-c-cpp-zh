The following two lines simply need to be added to the <head> of the mobile web app's HTML. The script checks the user's device, operating system and version, and displays the bubble only in appropriate configurations:

```
`<link rel="stylesheet" href="path/to/add2home.css">
<script type="application/javascript" src="path/to/add2home.js"></script>`
```

![](bbox=[0.15, 0.24, 0.51, 0.68])

FIGURE 5-17: The Add to Home pop-up on a mobile web app

# More iOS Tips and Tricks

iPhone and iPad have provided several other proprietary properties their browsers will recognize that help create a more native mobile web app experience:

```
`<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="black" />
<link rel="apple-touch-icon" href="iphone_tetris_icon.png" />
<link rel="apple-touch-startup-image" href="startup.png" />`
```