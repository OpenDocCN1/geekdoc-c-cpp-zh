# LISTING 19.4 continued

```
} #photos {
    display: none;
}
#show_e {
    display: block;
}
#show_p {
    display: block;
}
.fakelink {
    cursor:pointer;
    text-decoration: none;
    font-weight: bold;
    color: #E0A38E;
}
</style>
</head>
<body>
<h1>Steptoe Butte</h1>
<p><img src="steptoebutte.jpg" alt="View from Steptoe Butte"
style="float:left;margin-right:12px;margin-bottom:6px;border:1px
solid #000" />Steptoe Butte is a quartzite island jutting out of the
silty loess of the <a class="tip"
href="http://en.wikipedia.org/wiki/Palouse">Palouse</a> <span>Learn more
about the Palouse</span> <a href="hills in Whitman County, Washington.
The rock that the Palouse is over 400 million years old. In
comparison the Cascade Range is over 40 million years old, in
<a href="http://en.wikipedia.org/wiki/Columbia_River">Columbia
River</a>/ basalt that underlie the rest of the Palouse (such
"islands" of ancient rock have come to be called buttes, a
butte does not exceed its height).</p>
<p>A hotel built by Cashup Davis stood atop Steptoe Butte from
1888 to 1908, burning down several years after it closed. In 1946,
Virgil McCroskey donated 120 acres (0.49 km2) of land to form
Steptoe Butte State Park, which was later increased to over 150
acres (0.61 km2). Steptoe Butte is currently recognized as a
National Natural Landmark because of its unique geological
value. It is named in honor of <a
href="http://en.wikipedia.org/wiki/Colonel_Edward_Steptoe">
Colonel Edward Steptoe</a>.</p>
<div class="fakelink"
id="show_e"
onclick="document.getElementById('hide_e').style.display='none';
document.getElementById('elevation').style.display='inline' ;
">
&gt;&gt; Show Elevation</div>
<div class="fakelink"
id="hide_e"
onclick="this.style.display='none';
```