First, note that the style sheet for this layout is linked to with the `<link>` tag rather than included in the template. Because a template is used for more than one page, you want to be able to control the display elements of the template in the most organized way possible. This means we need only to change the definitions of those elements in one place—the style sheet.

Next, you’ll notice that the basic HTML is just that: extremely basic. And, truth be told, this basic HTML structure can be used for a fixed layout, a liquid layout, or a fixed/liquid hybrid you’ll see here because all the actual styling that makes a layout fixed, liquid, or hybrid happens in the style sheet.

What you actually have with the HTML structure in Listing 12.1 is an identification of the content areas you want to include in your site. This planning is crucial to any development; you have to know what you want to include before you even think about the type of layout you are going to use, let alone the specific styles that will be applied to that layout.

At this stage, the layout.css file includes only this entry:

```
body {
  margin:0;
  padding:0;
}
```

If you look at the HTML in Listing 12.1 and say to yourself “but those `<div>` elements will just stack on top of each other without any styles,” you are correct. As shown in Figure 12.6, there is no layout to speak of.

![](bbox=[0.12, 0.63, 0.5, 0.87])

FIGURE 12.6 A basic HTML template with no styles applied to the `<div>` elements.