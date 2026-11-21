Notice that all three versions have the same version number. These versions are marked with upgrade symbol options. The version is written as major.minor.patch. The use of the caret (^) indicates that you want to at least match the latest major version specified. The use of the tilde (~) indicates that you want to at least match the minor version. Omitting the caret and tilde indicates that you want to use the exact version.

4. Next, save bower.json. This will instruct Bower to reach out and install CoffeeScript. You can verify installation by opening Solution Explorer and navigating to the Dependencies/Bower folder. You should see the new library here. You can also right-click this entire folder and choose Restore Packages. Figure 17.13 shows an example.

![](bbox=[0.166, 0.288, 0.845, 0.68])

FIGURE 17.13 You can open the Bower folder and choose Restore Package to force install of a new package or version.

Note that you can use this same method to remove an installed package (right-click the package and choose Uninstall Package). Also, should you remove a reference from Bower.json, your installed package will now be marked “extraneous” indicating you can uninstall.

You can now work with CoffeeScript in your application.

Note that Visual Studio automatically restores packages when you open the solution. This includes getting updates based on your version numbers. Bower libraries are stored in your website directory under the folder bower_components. This folder is not in your solution because it is updated for you. You would not typically check in Bower components to source code control. Instead, these components are managed for you by Bower