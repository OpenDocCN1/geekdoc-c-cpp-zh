All of your code lives within your src folder, under your Package Namespace. The res folder holds layouts and resources for different hardware specs. HDPI, LDPI, and MDPI are the resolutions for which you can create images. The layout subfolder holds all of your XML layouts. These are how your application gets rendered. The code will be how to populate these layouts. All of your XML layouts are stored in the layout subfolder of res, and your code will be linked under the namespace in your src folder of the project view.

![](bbox=[0.73, 0.09, 0.92, 0.29])

# FIGURE 6-11: Basic project structure

The Android Manifest is the heart of your application. It holds the entire configuration of your app (Figure 6-12) — the permissions you request (Figure 6-14), the application attributes (Figure 6-13), and links to instrumentation to be attached to your app. You can edit this in Eclipse’s Manifest Editor or in XML (Figure 6-15) because that is how it is saved.

![](bbox=[0.15, 0.4, 0.86, 0.85])

# FIGURE 6-12: Main Manifest Editor