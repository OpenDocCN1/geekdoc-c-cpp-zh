![](bbox=[0.346, 0.112, 0.725, 0.205])

Figure 4.11 Photo gallery before transitions

![](bbox=[0.346, 0.26, 0.725, 0.455])

Figure 4.12 Photo gallery image on mouse hover

So, you can achieve small, subtle effects with transitions, but you can also use them to enhance the user experience of a page. Take the thumbnail photo gallery in Figure 4.11 as an example. Using the code in Listing 4.15, with a combination of rotate and scale, you create a nice hover effect to show the image at its full size, without the need of JavaScript, as shown in Figure 4.12.

# Listing 4.15 Animated Image Zoom on Mouse Hover

```
img {
    background: #fff;
    border: 1px solid #BFBFBF;
    display: block;
    float: left;
    height: 125px;
    margin: 0 10px 0 0;
    padding: 5px;
    width: 125px;
    -webkit-box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
    -moz-box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
    box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
    -webkit-transition: all 1s ease-in-out;
    -moz-transition: all 1s ease-in-out;
    -o-transition: all 1s ease-in-out;
}
```