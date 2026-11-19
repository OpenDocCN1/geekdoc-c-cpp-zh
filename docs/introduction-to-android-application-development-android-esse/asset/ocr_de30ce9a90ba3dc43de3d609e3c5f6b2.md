Here are some reasons you might want to include alternative resources within your application:

+   - To support different user languages and locales
+   - To support different device screen sizes, densities, dimensions, orientations, and aspect ratios
+   - To support different device docking modes
+   - To support different device input methods
+   - To provide different resources depending on the device's Android platform version

# Understanding How Resources Are Resolved

Here's how it works. Each time a resource is requested within an Android application, the Android operating system attempts to find the resource that is the best possible match for the job. In many cases, applications provide only one set of resources. Developers can include alternative versions of those resources as part of their application packages. The Android operating system always attempts to load the most specific resources available—the developer does not have to worry about determining which resources to load because the operating system handles this task.

There are four important rules to remember when creating alternative resources:

+   1. The Android platform always loads the most specific, most appropriate resource available. If an alternative resource does not exist, the default resource is used. Therefore, it's important to know your target devices, to design for the defaults, and to add alternative resources judiciously in order to keep your projects manageable.

+   2. Alternative resources must always be named exactly the same as the default resources and must be stored in the appropriately named directory, as dictated by a special alternative resource qualifier. If a string is called `strHelpText` in the `res/values/strings.xml` file, it must be named the same in the `res/values-fr/strings.xml` (French) and `res/values-zh/strings.xml` (Chinese) string files. The same goes for all other types of resources, such as graphics or layout files.

+   3. Good application design dictates that alternative resources should almost always have a default counterpart so that regardless of the device configuration, some version of the resource will always load. The only time you can get away without a default resource is when you provide every kind of alternative resource. One of the first steps the system takes when finding a best matching resource is to eliminate resources that are contradictory to the current configuration. For example, in portrait mode, the system would not even attempt to use a landscape resource, even if that is the only resource available. Keep in mind that new alternative resource qualifiers are added over time, so although you might think your application provides complete coverage of all alternatives now, it might not do so in the future.