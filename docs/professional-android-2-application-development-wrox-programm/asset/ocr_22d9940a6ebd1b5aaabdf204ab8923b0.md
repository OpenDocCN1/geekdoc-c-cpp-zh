+   - Composite and transformative Drawables such as:
+     - Rotate and Scale Drawables
+     - LevelListDrawables
+     - StateListDrawables

Remember when defining these assets to use density-independent pixels (dp).

Using scalable assets has the advantage of generic support for arbitrary screen sizes and resolutions, with the framework dynamically scaling your assets to produce the best possible image quality.

# Provide Optimized Resources for Different Screens

When using Drawable resources that cannot be dynamically scaled well, you should create and include image assets optimized for each pixel density category (low, medium, and high). Application icons are an excellent example of a resource that should be optimized for different pixel densities.

Using the resource framework described earlier in the chapter (and in Chapter 3), you can create annotated Drawable directories to store image assets for each supported density, as shown in the following list:

+   - res/drawable-ldpi
+   - res/drawable-mdpi
+   - res/drawable-hdpi

By creating assets optimized for the pixel density of the host platform you ensure that your UI will be crisp and clear and devoid of artifacts like aliasing and lost pixels — typical side effects of scaling.

Similarly, you should consider creating alternative layout definitions for different screen sizes. A layout optimized for a typical smartphone screen may crop important information on a small device, or appear too sparse when displayed on a large device such as a tablet.

Use the resource framework to annotate the layout resource folder to create specialized layouts for small, normal, and large screens, as shown in the following list:

+   - res/layout-small
+   - res/layout-normal
+   - res/layout-large

# Testing, Testing, Testing

With dozens of Android devices of varying screen sizes and pixel densities now available, it’s impractical (and in some cases impossible) to physically test your application on every device.

Android Virtual Devices are ideal platforms for testing your application with a number of different screen configurations. Virtual devices also have the advantage of letting you configure alternative platform releases (1.6, 2.0, 2.1, etc.) and hardware configurations (such as keyboards or trackballs).

You learned how to create and use Android Virtual Devices in Chapter 2, so this section will focus on how best to create virtual devices that are representative of different screens.