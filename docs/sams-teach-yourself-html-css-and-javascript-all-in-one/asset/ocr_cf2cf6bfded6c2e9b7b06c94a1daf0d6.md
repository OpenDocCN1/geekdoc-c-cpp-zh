inline elements. If several inline elements appear on the same line, you can set their vertical alignments the same to align them vertically. A good example would be a row of images that appear one after the next—the vertical-align property enables you to align them vertically.

Following are common values for use with the vertical-align property:

+   - top—Aligns the top of an element with the current line
+   - middle—Aligns the middle of an element with the middle of its parent
+   - bottom—Aligns the bottom of an element with the current line
+   - text-top—Aligns the top of an element with the top of its parent
+   - baseline—Aligns the baseline of an element with the baseline of its parent
+   - text-bottom—Aligns the bottom of an element with the bottom of its parent

Alignment works in conjunction with margins, padding, and—as you will learn in the next section—the float property to enable you to maintain control over your design.

# # Understanding the Float Property

Understanding the float property is fundamental to understanding CSS-based layout and design; it is one of the last pieces in the puzzle of how all these elements fit together. Briefly stated, the float property allows elements to be moved around in the design such that other elements can wrap around them. You will often find float used in conjunction with images (as you saw in Chapter 8), but you can—and many designers do—float all sorts of elements in their layout.

Elements float horizontally, not vertically, so all you have to concern yourself with are two possible values: right and left. When used, an element that floats will float as far right or as far left (depending on the value of float) as the containing element will allow it. For example, if you have three <div>s with float values of left, they will all line up to the left of the containing block element. If you have your <div>s within another <div>, they will line up to the left of that element, even if that element itself is floated to the right.

Floating is best understood by seeing a few examples, so let’s move on to Listing 9.3. This listing simply defines three rectangular <div>s and floats them next to each other (floating to the left).