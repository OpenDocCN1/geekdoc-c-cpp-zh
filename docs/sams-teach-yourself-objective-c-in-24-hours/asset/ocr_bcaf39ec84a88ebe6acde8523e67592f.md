# APPENDIX B
Apps, Packages, and Bundles

Apps, packages, and bundles are interrelated terms that describe the way in which apps and other software products are distributed. Bundles provide a convenient and structured way to keep together the various files that make up a project. These files can include the code itself, resources such as images and sound, localizable strings, icons, and various other files. Some file types, such as resource files, are standard (txt, rtf, mov, and the like), whereas others, such as property lists (plist files), are specific to the Apple frameworks and operating system.

Bundles are used to assemble files for apps, frameworks, plug-ins, and Dashboard widgets. Each type of bundle has its own structure. This means that, given a bundle, the operating system can determine its type and, therefore, what should happen if the user tries to do something with the bundle.

> NOTE
> The most common thing that a user does with a bundle is to try to launch it if it is an app.

The bundle structure is the same on both OS X and iOS, although there are differences in the presentation of the bundle to users. On OS X, bundles are presented in the Finder as packages. A package is a directory of files that is displayed on the desktop and in Finder windows as a single file.

If you Command-click on a package, you bring up a shortcut menu containing the commands that are relevant for that object. In the case of a package, the first command is Show Package Contents, which opens a new Finder window focused on the top level of the bundle. With that window, you can navigate through the package directory and open other files.

# Looking Inside a Project Bundle

Most of the time, people do not open a bundle’s package. If you are a developer, you use Xcode, and it opens the files for the project; you can view them in the project navigator. When you build a project, Xcode creates a bundle that assembles the various files into a bundle.