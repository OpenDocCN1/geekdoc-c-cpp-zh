# The CSS file for the Shopping Cart application

```
/*** Bootstrap overrides ***/
.container {
    border:1px solid #cecece;
    margin-top: 1em;
}

.jumbotron {
    background: url("/Images/banner.jpg");
    background-size: 100% 100%;
    margin-top: 1em;
}

.btn {
    margin-bottom: 1em;
}

label {
    font-weight: normal;
}

/*** server controls ***/
#lblUnitPrice {
    font-weight: bold;
}

#lstCart {
    min-height: 8em;
}
```

# Description

+   - This CSS style sheet adjusts the Bootstrap container, jumbotron, and btn classes and overrides the default Bootstrap style for the label element.
+   - It also adds some custom styles for individual label and list box server controls.