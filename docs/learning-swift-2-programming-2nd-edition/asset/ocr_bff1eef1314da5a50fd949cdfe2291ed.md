# Step 1: Create the World

Our first step in creating our game is to create our world with the assets we have. We are going to create each level from our info.plist, and that way we can load as many levels as we want. By storing level data in our info.plist, we won't have to change any code to create new levels for the game. The info.plist is really just a giant dictionary that you can edit without having to change any code. It can be accessed from your code by using NSBundle.

# Create the Levels

Open up your info.plist by clicking on it. The plist editor appears and you can add new rows for your levels by right-clicking in the whitespace below the list and clicking Add Row (see Figure 10.1).

![](bbox=[0.13, 0.31, 0.86, 0.76])

You can name your new row Levels and set the Type to be Array. At this point your array of levels will have 0 items in it. Each level will be an element of the array, so add a new level to your Levels. The easiest way to do this is to expand the Levels by clicking the arrow to the left of it and clicking the plus button, which will add a new element to the array (see Figure 10.2).