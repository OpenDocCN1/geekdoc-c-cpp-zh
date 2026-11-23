Do not stack multiple fixed menus on top of each other, and reconsider the size and scope of an application if you have a fixed menu at both the top and bottom of a screen. The style, such as whether the menu goes across the top or bottom of the viewport, will be largely determined by the mobile device.

# Expandable Menu

When all function options for one page cannot fit on the viewport, an expanding menu can provide selectively available options: a full menu similar to the one shown in Figure 4-9 will reveal once prompted. A gesture, like a swipe or double tap, may prompt the reveal as well as selecting an on-screen icon. Soft keys — hardware buttons connected to on-screen labels — may also prompt a menu to reveal. Users often benefit from multiple access options, especially for the harder-to-find gestural prompts.

![](bbox=[0.69, 0.22, 0.88, 0.45])

FIGURE 4-9: Expandable menu

Users may exit a menu using a back button, a close button that is part of the revealed menu list, or by toggling with the same gesture or soft key that prompted the reveal. Try to keep close functionality on the screen while the menu is revealed.

# Scroll

As in the case of a revealable menu giving additional functionality, there will often be more content on a screen than can be seen in the device viewport.

It is best to limit scrolling, limiting application screens to the size of the viewport whenever possible. Some types of apps you develop will require scrolling to present data to the user effectively, such as an email client. When scrolling must occur, check that the design communicates the area that can be scrolled, the current context of a user, and the ratio of the current view to the total content available.

Easy navigation keeps people connected, instead of losing users to navigational frustrations. Only in-focus items should be able to scroll. Make an application more immersive, incorporating gestures such as tilting to scroll through content. Make sure that scrolling takes place only on a single axis, if possible. When scrolling must occur both horizontally and vertically, consider providing a thumbnail of the user’s place within the entire scrolling area.

The vertical list (Figure 4-10) simply displays textual information, and is the foundation of information display on many mobile devices. This design pattern works the same no matter how many results are returned. By stacking one line on top of another, each item takes up an entire line; this can be horizontally inefficient, but a potentially good source of white space.