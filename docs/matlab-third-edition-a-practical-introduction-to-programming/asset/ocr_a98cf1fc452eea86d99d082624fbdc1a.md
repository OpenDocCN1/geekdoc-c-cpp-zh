+   - When a GUI has a lot of objects, creating a structure to store the handles can be useful. Investigate the **guihandles** function, which accomplishes this.
+   - Investigate the **uitable** function. Use it to create a GUI that demonstrates a matrix operation.
+   - Beginning with MATLAB Version R2012b, GUIs can be packaged as apps! Under the Search Documentation under GUI Building, read how to do this in the category "Packaging GUIs as Apps". Apps can be shared with other users. There is also a lot of information on apps (creating them, downloading them, modifying them, and so forth) under "Desktop Environment".

# ## Summary

# ### Common Pitfalls

+   - Confusing true color and colormap images.
+   - Forgetting that **uicontrol** object positions are within the Figure Window, not within the screen.

# ### Programming Style Guidelines

+   - Make a GUI invisible while it is being created, so that everything becomes visible at once.

| MATLAB Functions and Commands | | |
| :--- | :--- | :--- |
| chirp | soundp | uipanel |
| gong | colormap | uibuttongroup |
| laughter | jet | root |
| splash | image | uicontrol |
| train | imread | movegui |
| handel | imwrite | |

# ## Exercises

+   1. Load two of the built-in MAT-file sound files (e.g., **gong** and **chirp**). Store the sound vectors in two separate variables. Determine how to concatenate these so that the **sound** function will play one immediately followed by the other; fill in the blank here:
+      `sound( , 8192)`

+   2. The following function **playsound** plays one of the built-in sounds. The function has a cell array that stores the names. When the function is called, an integer is passed, which is an index into this cell array indicating the sound to be played. The default is "train", so if the user passes an invalid index, the default is used.