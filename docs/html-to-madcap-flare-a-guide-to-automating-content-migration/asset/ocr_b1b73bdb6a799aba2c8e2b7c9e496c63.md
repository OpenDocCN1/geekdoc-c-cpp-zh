you do not need to worry about managing .props files; they automatically follow the original file.

# ## 16.2.4. Excluding files by unlinking

When you create a new derived project from a template, it makes sense to include all files, then unlink those that you need to change. For a new project, there is no risk to this strategy, because there is no possibility that a file will be overwritten. However, this is not the case when you link an existing project to a source project. Therefore, you should be careful to avoid overwriting files if you choose to use this strategy with existing projects.

# ## 16.2.5. Excluding files by manipulating XML

You can exclude files by manipulating the XML directly. However, if you choose this method, I suggest that you first exclude files using the Flare interface, then look at the changes Flare makes to the XML files. This will give you a good idea as to how Flare marks up exclusions.

For example, if you include only topic files, Flare will set the `IncludePattern` attribute on the `<CatapultProject>` tag in the .flprj file to *.htm. You can experiment by making other changes through the UI and then observing how the files described in Section 15.3, “Understanding imported projects” change.

You can exclude files by manually creating a .flprj file and a .flimpfl file, but this method is probably only of interest if you write a script to exclude files programmatically. If you choose this method, be sure to back up your existing project at every stage.

# ## 16.3. Running the Import Flare Project Wizard

With this preliminary work done, you can link to the source project. Open the import wizard as described in Section 14.2, “Using the Import Flare Project Wizard” Select the source project on the first screen and proceed to the options screen shown in Figure 16.1.