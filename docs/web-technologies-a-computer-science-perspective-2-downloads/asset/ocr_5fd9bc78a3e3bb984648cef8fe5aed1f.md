![](bbox=[0.226, 0.093, 0.783, 0.513])

FIGURE 3.8 Browser rendering of Selectors.html after applying style sheet sel-demo.css.

```
```
<p id="p3">
...
</p>
```
```

then the following rule will cause this paragraph (and another element with id value p1, if such an element exists) to be displayed with an aqua background:

```
```
#p1, #p3 { background-color:aqua }
```
```

Note that id values are case-sensitive, so this rule will not apply to an element that has an id value of P1. This is why the first paragraph in Figure 3.8 does not have a background color.

Another HTML attribute that is frequently used with style sheets is class. This attribute is used to associate style properties with an element as follows. First, the style sheet must contain one or more rulesets having class selectors, which are selectors that are preceded by a period (.), such as .takeNote in the rule

```
```
#p4, .takeNote { font-style:italic }
```
```