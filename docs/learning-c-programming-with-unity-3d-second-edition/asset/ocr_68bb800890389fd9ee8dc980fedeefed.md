The Unity 3D installer also installed Visual Studio Community, the IDE used to edit code. We haven't written any C# yet, so we haven't gotten to Visual Studio, but that will come soon enough. Before that, we'll want to make sure that we're not too surprised by what we're about to get into.

# ## 2.4.1.6 Assets Directory

A Unity Project is a collection of many files and directories that store settings and assets used to build a game. Programming projects are made of many small text files called source files. In addition to these files, Unity includes 3D models, textures, sounds, and other resources used to build a game.

The primary location for all your C# files and assets is the Assets directory. If you add a file outside this directory, your game will not be able to access it. When a project gets bigger, subdirectories in the Assets directory help keep your game organized. How you organize is up to you and your team; however, when you move or rename files it's best to do that from inside Unity 3D.

Living next to every file in the Assets directory is a meta file. This meta file helps Unity 3D identify the file, as well as keep track of any settings related to that file. For instance, the SampleScene.unity generated with a new Unity Project has a neighboring meta file that looks like the following:

![](bbox=[0.3, 0.35, 0.7, 0.4])

Open that meta file in Visual Studio and you'll see something like the following:

```
```
SampleScene.unity.meta   x
1 fileFormatVersion: 2
2 guid: 99c9720ab35a60a642a771bea13969a05
3 DefaultImporter:
4   externalObjects: {}
5   userData:
6   assetBundleName:
7   assetBundleVariant:
8
```
```

You should never need to directly edit a meta file, but it's important to know why it's there. When you share your game project, you'll want to include all the generated .meta files. Otherwise, your settings for each object in the scene might get lost!

![](bbox=[0.17, 0.7, 0.83, 0.92])