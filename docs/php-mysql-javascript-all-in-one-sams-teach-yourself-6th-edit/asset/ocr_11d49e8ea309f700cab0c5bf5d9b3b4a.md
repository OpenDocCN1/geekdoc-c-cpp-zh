```
```css
#left_side ul {
	list-style: none;
	margin: 12px 0px 0px 12px;
	padding: 0px;
}
```
```

```
```css
#left_side li a:link, #nav li a:visited {
	font-size: 12pt;
	font-weight: bold;
	padding: 3px 0px 3px 3px;
	color: #000000;
	text-decoration: none;
	display: block;
}
```
```

```
```css
#left_side li a:hover, #nav li a:active {
	font-size: 12pt;
	font-weight: bold;
	padding: 3px 0px 3px 3px;
	color: #ffffff;
	text-decoration: none;
	display: block;
}
```
```

# # Considering a Responsive Web Design

In 2010, web designer Ethan Marcotte coined the term _responsive web design_ to refer to a web design approach that builds on the basics of fluid design you just learned a bit about. The goal of a responsive web design is that content is easy to view, read, and navigate, regardless of the device type and size on which you are viewing it. In other words, a designer who sets out to create a responsive website is doing so to ensure that the site is similarly enjoyable to and usable by audience members viewing on a large desktop display, a small smartphone, or a medium-size tablet.

The underlying structure of a responsive design is based on fluid (liquid) grid layouts, much as you learned about earlier in this chapter, but with a few modifications and additions. First, those grid layouts should always be in relative units rather than absolute ones. In other words, designers should use percentages rather than pixels to define container elements.

Second—and this is something we have not discussed previously—all images should be flexible. By this, I mean that instead of using a specific height and width for each image, we use relative percentages so that the images always display within the (relatively sized) element that contains them.