| Field Name | Description |
| :--- | :--- |
| name | Character's full name |
| class | Character's class (warrior, etc.) |
| race | Character's race (human, etc.) |
| desc | Short description of this character |
| str | Strength attribute |
| dex | Dexterity attribute |
| sta | Stamina attribute |
| int | Intellect attribute |
| cha | Charisma attribute |
| hitpoints | Hit points (health) |
| anim_walk_filename | Walk animation filename |
| anim_walk_width | Walk animation frame width |
| anim_walk_height | Walk animation frame height |
| anim_walk_columns | Walk animation sheet columns |
| anim_attack_filename | Attack animation filename |
| anim_attack_width | Attack animation frame width |
| anim_attack_height | Attack animation frame height |
| anim_attack_columns | Attack animation sheet columns |
| anim_die_filename | Die animation filename |
| anim_die_width | Die animation frame width |
| anim_die_height | Die animation frame height |
| anim_die_columns | Die animation sheet columns |
| dropgold1 | Minimum drop gold |
| dropgold2 | Maximum drop gold |

functionality for game characters as well! We have a great character editor available, but it uses a _lot_ of data to define a character with unique properties, so we need a class to handle characters as well. I want to be able to load a char file and have the class automatically load the three sprite sheets (for walking, attacking, and dying). The class should also keep track of which “state” it’s in, and draw the appropriate sprite animation automatically based on the animation state and all of the animation properties, completely wrapped up in a single Draw() routine. Here’s an example:

```
Character hero = new Character(ref game);
hero.Load("paladin.char");
```