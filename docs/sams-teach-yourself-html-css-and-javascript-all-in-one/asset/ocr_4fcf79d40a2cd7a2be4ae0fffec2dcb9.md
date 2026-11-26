# LISTING 11.2 Continued

```
width:60px;
height:90px;
}
#IEA1 a {
top:100px;
left:320px;
width:170px;
height:125px;
}
#IEA2 a {
top:225px;
left:375px;
width:120px;
height:115px;
}
</style>
</head>
<body>
<div id="theImg">
<ul>
<li id="ss"><a href="[some URL]"
title="SugarHot"><span>SugarHot</span></a></li>
<li id="gn"><a href="[some URL]"
title="Genuine Needle"><span>Genuine Needle</span></a></li>
<li id="ib"><a href="[some URL]"
title="Irish Breakfast"><span>Irish Breakfast</span></a></li>
<li id="IEA1"><a href="[some URL]"
title="Irish Breakfast"><span>Irish Breakfast</span></a></li>
<li id="IEA2"><a href="[some URL]"
title="IngenuiTEA"><span>IngenuiTEA</span></a></li>
</ul>
</div>
</body>
</html>
```

As shown in Listing 11.2, the style sheet has quite a few entries but the actual HTML is quite short. List items are used to create five distinct clickable areas; those “areas” are list items given a specific height and width and placed over an image that sits in the background. If the image is removed from the background of the <div> that surrounds the list, the list items still exist and are still clickable.

Let’s walk through the style sheet so that you understand the pieces that make up this XHTML and CSS image map, which is—at its most basic level—just a list of links.