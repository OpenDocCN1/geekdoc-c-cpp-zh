```
git push

alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 402 bytes | 402.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/SharpWithUnity/BookContents.git
f016455..70a7a4  master -> master

alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$
```

Depending on how you’ve set your security settings you may need to enter a user name and password. Once that’s done your commit will be pushed into GitHub. This means that even if your computer gets eaten by zombies, your work is safe on GitHub.

The pattern that we repeat is Add Commit Push. Every time you want to create a save point for your work, remember “Add. Commit. Push” to create a checkpoint.

To inspect your work, go to your GitHub page in a web browser.

![](bbox=[0.15, 0.43, 0.85, 0.56])

The changes you’ve made to your README.md will appear in your fork of the repo.

# ## 3.3 Let’s Build a Game—Part 1

An additional resource for you is a Unity “SampleGame” found in the SampleGame directory in the BookContents Git repo. A small set of free to use assets are ready for you to use in your own projects. This project also contains many helper objects that will show you how games are built.

Often, small game studios store their art assets in the Git repo along with the source code for the game. I’ve stored some asset files in the Art Assets directory next to the Unity Project. Feel free to inspect the 3D models in Blender and the 2D assets in Gimp. Both Blender and Git are open source and free to use for noncommercial use.

In the Unity Project directory called Unity-SampleGame you’ll find that Assets has various directories to keep the Assets directory relatively organized. All the assets used specifically for the sample game are under the SampleGame sub-directory. In there, you’ll find Meshes, Prefabs, Materials, Textures, Scripts, and others have their own homes. Starting many projects in Unity 3D has formed a habit of organization. Your projects don’t need to follow the same pattern, but anything similar will help in the future.

When an asset from the Unity asset store is downloaded, you’ll usually find that it will live in its own directory, not unlike the one created for SampleGame. This convention of creating a directory in Assets for your own work is standard and should be followed to avoid conflicting files.

To get started with a new Unity 3D project you’ll want to look at a checklist of a few settings before using source control. First are the meta files. Unity 3D creates additional text files that help link different assets to