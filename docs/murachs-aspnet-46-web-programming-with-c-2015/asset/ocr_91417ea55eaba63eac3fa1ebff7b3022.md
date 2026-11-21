# More CSS classes for creating navbars

| Class | Description |
| :--- | :--- |
| navbar-static-top | Makes the navbar the full width of the viewport; scrolls off the screen when the user scrolls down. |
| navbar-fixed-top | Makes the navbar stay at the top of the screen even when the user scrolls. Will overlay other content unless you add padding to the top of the body. |
| navbar-fixed-bottom | Makes the navbar stay at the bottom of the screen even when the user scrolls. Will overlay other content unless you add padding to the bottom of the body. |
| navbar-inverse | Modifies the look of the navbar by inverting its default colors. |

# A static navbar that's displayed at the top of the screen

![](bbox=[0.15, 0.33, 0.81, 0.45])

```
`<nav class="navbar navbar-default navbar-static-top">...</nav>`
`<div class="container">...</div>`
```

# A navbar that's fixed at the bottom of the screen

![](bbox=[0.15, 0.54, 0.81, 0.61])

```
`<div class="container">`
`<nav class="navbar navbar-default navbar-fixed-bottom">...</nav>`
`...`
`</div>`
```

# The rule set that sets the bottom padding

```
`body { padding-bottom: 70px; }`
```

# An inverse navbar that's fixed at the bottom of the screen

![](bbox=[0.15, 0.77, 0.81, 0.84])

```
`<nav class="navbar navbar-inverse navbar-fixed-bottom">...</nav>`
```