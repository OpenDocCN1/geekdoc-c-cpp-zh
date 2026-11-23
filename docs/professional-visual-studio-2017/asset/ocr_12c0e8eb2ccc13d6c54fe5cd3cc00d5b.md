![](bbox=[0.255, 0.088, 0.745, 0.32])

# FIGURE 19-8

When the `package.json` file is saved, the contents of the npm node in your project are updated accordingly. The biggest difference between the previously updated packages and the new packages is that the new package name doesn't have a version number. Instead, there is a `(missing)` to indicate that the package has not yet been downloaded.
In fact, there are actually three types of nodes in the npm section of your project, as shown in Figure 19-9. When the package is downloaded, the name of the package followed by the version number appears. When a new package is added, the name of the package indicates that it is missing. And when a package that had previously been downloaded but is no longer in the list of dependencies in `package.json`, the package name includes `(not listed in package.json)`.