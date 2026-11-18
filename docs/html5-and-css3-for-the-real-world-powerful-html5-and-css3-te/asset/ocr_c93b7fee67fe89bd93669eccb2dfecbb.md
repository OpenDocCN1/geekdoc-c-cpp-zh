white drop shadow on the bottom right, providing a bit of depth.7 The tagline in the site header also has a drop shadow, but is all lowercase. The taglines for the articles, meanwhile, have no drop shadow.

We know that we can target all these elements without using classes. Let's do that without any additional markup:

```
```css
h1, h2 {
\ttext-transform: uppercase;
\ttext-shadow: 1px 1px #FFFFFF;
}
:not(article) > header h2 {
\ttext-transform: lowercase;
\ttext-shadow: 1px 1px #FFFFFF;
}
```
```

The first declaration targets all the h1 and h2 elements on the page. The second targets all the h2 elements that are in a header, but only if that header is not nested in an article element.

Our text shadows are a solid white, so there's no need to use alpha transparent colors or a blur radius.

# Up Next

Now that we have shadows and rounded corners under our belt, it's time to have some more fun with CSS3. In the next chapter, we'll be looking at CSS3 gradients and multiple background images.