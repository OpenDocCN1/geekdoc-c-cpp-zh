vendors can list their application not only on Google Play or vendor-specific marketplaces, but also on the Amazon App Store. You often find on cheap and imported Android devices a version of Google Play that is maintained by the manufacturer. They pick and choose what applications are available from the whole set in the marketplace. You should develop as you expect to be available to all Android devices; just note when purchasing large quantities for an enterprise deployment that you will have to watch out for these inconsistencies.

The version of the Android SDK that you need to support depends on what devices you want to support. If you want to target most phones available right now, you should support Android 2.2 or 2.3. “Gingerbread” (2.3) is the last widely available version for those devices. The Android 3.x versions are for tablets, such as the Samsung Galaxy Tab. The Android 4.x versions are the newest, and are a combination of the Android 2.x and Android 3.x functionality meant to pull back on the version splintering seen in devices, but not many devices currently in release support it.

Once you have decided on a version to deploy your application against, you need to set up your development environment. In the next section you will learn all about configuring your IDE, Java and Android SDKs, and building emulators.

# GETTING THE TOOLS YOU NEED

This section paraphrases the installation instructions from the Android Developer section, and we added some personal notes from our experiences.

# Downloading and Installing JDK

The first thing that you need to do to develop Android applications is to visit http://www.oracle.com/technetwork/java/javase/downloads/index.html and ensure that you have the Java JDK installed. Because so many different acronyms and versions appear on the Java download website, Figure 6-1 points you in the direction you need to get past all of the potential distractions on that site.

The JDK is the Java Development Kit. You need this package to do any Java development on your machine, Android or otherwise. Be sure to look for the Java Platform, Standard Edition JDK.

![](bbox=[0.52, 0.59, 0.93, 0.83])

FIGURE 6-1: JDK download page

# Downloading and Installing Eclipse

After you have successfully installed the JDK, you will need a development environment.

The open source IDE Eclipse is recommended by Android directly in its documentation. You are not limited only to Eclipse, but the tooling has been honed over time to be the easiest solution to