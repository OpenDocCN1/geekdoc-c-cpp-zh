# # Specificity and Conflicts

In the previous chapter we mentioned that browsers apply various rules of precedence when style rules conflict. It gets much more complicated when you have class selectors, ID selectors, and context selectors in your CSS file. Consider the HTML and CSS code shown in Example 4.9. All of the rules apply to the paragraph shown, and they all conflict. Which one will be used?

```
```html
<div id="top">
 <p class="new">Where do I go?</p>
</div>
```
```

```
```css
div p { text-align: left; }
#top > p { text-align: center; }
p { text-align: right; }
.new { text-align: justify; }
```
```

![](bbox=[0.45, 0.33, 0.57, 0.35])

# ## Example 4.9 CSS specificity and conflicts

The answer is that the second rule "wins" in this case because it is considered to be the most specific. CSS applies rules of _specificity_ to decide which one should win when two or more rules conflict. Each rule's overall selector is given a score based upon approximately the following rules. The rule with the highest score wins if there is a conflict.

> > **specificity**
> > The measure of how tightly a rule matches a given element; used to decide which rule to use in case of a conflict.

+   - Any HTML element mentioned in the rule scores 1 point.
+   - Any class mentioned in the rule scores 10 points.
+   - Any ID mentioned in the rule scores 100 points.

Based on these rules, we show the specificity scores for several selectors in Table 4.2.

| CSS selector | Specificity |
| :--- | :--- |
| p | 1 (one HTML element selector) |
| div > p | 2 (two element selectors) |
| .banner | 10 (one class selector) |
| p.banner | 11 (one element and one class selector) |
| div.box > p | 12 (two elements and one class selector) |
| div.box > p.banner | 22 (two elements and two class selectors) |
| #logo | 100 (one ID selector) |
| body #logo .box p.banner | 122 (one ID selector, two classes, two elements) |

# ## Table 4.2 Specificity examples

Most web programmers don't have all of these rules of specificity memorized. We just vaguely remember that IDs are very specific because they target an individual element, so rules with IDs usually win. Classes are also fairly specific, because paragraphs with class "foo" are less common than all