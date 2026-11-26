![](bbox=[0.12, 0.13, 0.62, 0.42])

FIGURE 5.4
The results of using the text alignment in Listing 5.4.

The use of `<div style="text-align:center">` ensures that the content area, including the two headings, are centered. However, the text alignment of the individual paragraphs within the `<div>` override the setting and ensure that the text of the first paragraph is left-aligned, the second paragraph is centered, and the third paragraph is right-aligned.

# The Three Types of HTML Lists

For clarity, it's often useful to present information on a web page as a list of items. There are three basic types of HTML lists. All three are shown in Figure 5.5, and Listing 5.5 reveals the HTML used to construct them.

+   ▶ **Ordered list**—An indented list that has numbers or letters before each ordered list item. The ordered list begins with the `<ol>` tag and ends with a closing `</ol>` tag. List items are enclosed in the `<li></li>` tag pair, and line breaks appear automatically at each opening `<li>` tag. The entire list is indented.

+   ▶ **Unordered list**—An indented list that has a bullet or other symbol before each list item. The unordered list begins with the `<ul>` tag and closes with `</ul>`. Like the ordered list, its list items are enclosed in the `<li></li>` tag pair. A line break and symbol appear at each opening `<li>` tag, and the entire list is indented.