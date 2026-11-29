+   1. Open the original project folder and locate the `Config` folder. Select its contents and copy them. In the `Config` folder of the new project, past these contents. Opt to replace existing files. Now all of the configurations will exist in the new project including input mappings.

In the new project, you can prove this to yourself by going to `Edit -> Project Settings -> Input` and see all the configured input mappings.

Now we are ready to migrate all of the content we used in the original project to the new one.

# Migrating Assets from the Old Project to the New Project

Open the old project. Find the Soul Cave level in the **Content Browser** under `Content -> SoulCave -> Maps` . Right-click on `LV_Soul_Cave` and select `Asset Actions... -> Migrate` . Click **Okay** and find the `Content` folder of the new project and select it.

When the migration is successful, the level will exist in the new project along with everything in it. This means any assets that weren't used will not be there.

We now have a working game project that only includes what we use. We are now ready to package the game!

# Packaging the Game

Packaging a game in Unreal Engine is relatively straightforward. Go to `File -> Package Project -> Windows -> Windows 64 bit` .