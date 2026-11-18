The picture element has its accompanying source elements (which are also used for video and audio elements, as described in Chapter 5), in addition to some new attributes such as `srcset` and `sizes`. These two attributes can be used on `picture`, `img`, and `source`.

For a good discussion of the way these new features are used in responsive image implementations, see this excellent article by Eric Portis on *A List Apart*.<sup>12</sup>

# ## Other Notables

Here are some further new HTML5 features you'll want to look at using, each with varying levels of browser support:

+   - The `dialog` element, which represents “a part of an application that a user interacts with to perform a task; for example, a dialog box, inspector, or window.”
+   - The `download` attribute for `a` elements, used to indicate that the targeted resource should be downloaded rather than navigated to (useful for PDFs, for example).
+   - The `sandbox` and `seamless` attributes for `iframe` elements. `sandbox` lets you run an external page with restrictions and the `seamless` attribute integrates the `iframe` content more closely with the parent document, adopting its styles more seamlessly.
+   - The `menu` element and its `menuitem` child elements, which allow you to create a list of interactive commands. For example, you can mark up an `Edit` menu with options for `Copy`, `Cut`, and `Paste`, adding scripting functionality as needed.
+   - The `address` element, which lets you mark up contact information applying to the nearest `article` or `body` element.

There are other new elements not discussed here, simply because of lack of space. Be sure to check out the specs from time to time to see if anything new has been added or changed.<sup>13</sup>