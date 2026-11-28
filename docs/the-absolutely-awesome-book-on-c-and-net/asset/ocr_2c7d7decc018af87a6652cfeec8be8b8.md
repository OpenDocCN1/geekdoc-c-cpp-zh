To create your own strong-named assembly, you first need to generate a strong name key and then use it to sign the assembly after the build. The easiest way to achieve that is by using Visual Studio. The Signing tab of the project properties window contains all the required configuration settings:

+   Sign the assembly checkbox

+   Choose a strong name key file dropdown

![](bbox=[0.105, 0.253, 0.885, 0.548])

Figure 2: Signing tab in the project properties window

The dropdown will list all the key files which are already included in the project. On top of that there are two more options available:

+   Browse... allows you to select a key file from elsewhere in the file system. It will automatically be copied to your project folder.

+   New... opens a dialog which you can use to create a new key file if you don't have one yet.