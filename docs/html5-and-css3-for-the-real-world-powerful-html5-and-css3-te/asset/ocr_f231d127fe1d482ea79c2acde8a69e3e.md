```
-webkit-transform: translate(45px, -45px); /* iOS8, Android
<= 4.4.3, BB10 * /
-ms-transform: translate(45px, -45px); /* IE 9 only * /
transform: translate(45px, -45px);
```

If you only want to move an element vertically or horizontally, you can use the translatex or translatey functions respectively. To move 45px to the right along the x axis, include:

```
transform: translateX(45px);
```

To move up along the y axis by 30px, include:

```
transform: translateY(-30px);
```

For our ad, we want to move the word “dukes” over to the right when the user hovers over it, as if it had been punched by our mustachioed pugilist. In the markup, we have:

```
<h1>Put your <span>dukes</span> up, sire!</h1>
```

Let’s apply the style whenever the user hovers over the h1. This will make the effect more likely to be stumbled across than if it was only triggered by hovering over the span itself:

```
.ad-ad2 h1:hover span {
    color: #494848;
    transform: translateX(40px);
}
```

Wait—this doesn’t work. What gives?

Transforms don’t work on inline elements. But that’s easy enough to fix. We’ll just add display: inline-block; to our span: