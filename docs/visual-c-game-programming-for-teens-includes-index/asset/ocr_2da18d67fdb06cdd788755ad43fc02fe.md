![](bbox=[0.11, 0.1, 0.78, 0.53])

# Figure 14.1 Creating a new player spawn flag in the level file.

the dungeon level every time—no more random or fixed locations! We’re going to write some code to make this happen and then re-use that code for positioning treasures and monsters in the level as well.

Take a look at Figure 14.1. At the upper-left corner of the level is a highlighted tile. I chose a meaningless tile to place there simply to show the player’s spawn point. In a real game you would want to add new tile artwork representing a ladder or stairway. You can use any of the four data fields to represent the player spawn flag. We just going to use Data 1, the first of the four fields. But what goes here? These fields can contain text or numeric values. What if we use text? In that case, you might actually write “ENTRY” here; and for the exit tile, “EXIT.” That does seem more intuitive than numbers or codes, doesn’t it? This is really a matter of preference. Some programmers might prefer numbers, while others