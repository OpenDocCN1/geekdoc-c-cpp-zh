```
LISTING 11.5 Continued
<li><a href="#*">Products</a>: Our products are the best.</li>
<li><a href="#*">Support</a>: It is unlikely you will need support,
but we provide it anyway.</li>
<li><a href="#*">Press</a>: Read what others are saying (about how
great we are).</li>
</ul>
</div>
</body>
</html>
```

![](bbox=[0.11, 0.3, 0.58, 0.58])

FIGURE 11.13 Creating functional—but not necessarily beautiful—horizontal navigation using inline list elements.

Modifying the display of this list occurs purely through CSS; the structure of
the content within the HTML itself is already set. To achieve the desired dis-
play, use the following CSS. First, modify the <div> with the id of nav to be
a particular width, display a background color and border, and use a top
margin of 85 pixels (so that it displays near the bottom of the logo).

```
#nav {
float:left;
margin: 85px 0px 0px 0px;
width: 400px;
background-color: #828794;
border: 1px solid black;
}
```

The definition for the <ul> remains the same as in Listing 11.5, except for
the changes in margin and padding:

```
#nav ul {
margin: 0px;
```