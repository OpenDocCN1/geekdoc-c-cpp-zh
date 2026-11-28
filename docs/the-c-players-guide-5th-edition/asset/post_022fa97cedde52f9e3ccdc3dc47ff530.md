
## EXPANSIONS

The following six challenges extend the basic Fountain of Objects game in different ways. If you do the core Fountain of Objects challenge above, pick two of the following challenges. If you choose the Expansions path and start with my code from the website, complete five of the following.

| Boss Battle | Small, Medium, or Large | 100 XP |
|---|---|---|

![](img/9ce8c0e963fe8294e46e67b61b01d03b_263_0.png)

The larger the Cavern of Objects is, the more difficult the game becomes. The basic game only requires a small 4x4 world, but we will add a medium 6x6 world and a large 8x8 world for this challenge.

### Objectives:

- Before the game begins, ask the player whether they want to play a small, medium, or large game. Create a 4x4 world if they choose a small world, a 6x6 world if they choose a medium world, and an 8x8 world if they choose a large world.
- Pick an appropriate location for both the Fountain Room and the Entrance room.
- Note: When combined with the Amaroks, Maelstroms, or Pits challenges, you will need to adapt the game by adding amaroks, maelstroms, and pits to all three sizes.

| Boss Battle | Pits | 100 XP |
|---|---|---|

![](img/9ce8c0e963fe8294e46e67b61b01d03b_263_1.png)

The Cavern of Objects is a dangerous place. Some rooms open up to bottomless pits. Entering a pit means death. The player can sense a pit is in an adjacent room because a draft of air pushes through the pits into adjacent rooms. Add pit rooms to the game. End the game if the player stumbles into one.

### Objectives:

- Add a pit room to your 4x4 cavern anywhere that isn't the fountain or entrance room.
- Players can sense the draft blowing out of pits in adjacent rooms (all eight directions): “You feel a draft. There is a pit in a nearby room.”
- If a player ends their turn in a room with a pit, they lose the game.
- Note: When combined with the Small, Medium, or Large challenge, add one pit to the 4x4 world, two pits to the 6x6 world, and four pits to the 8x8 world, in locations of your choice.

| Boss Battle | Maelstroms | 100 XP |
|---|---|---|

![](img/9ce8c0e963fe8294e46e67b61b01d03b_263_2.png)

The Uncoded One knows the significance of the Fountain of Objects and has placed minions in the caverns to defend it. One of these is the maelstrom—a sentient, malevolent wind. Encountering a maelstrom does not result in instant death, but entering a room containing a maelstrom causes the player to be swept away to another location. The maelstrom also moves to a new location. If the player is moved to another dangerous location, such as a pit, that room's effects will happen upon landing in that room.

A player can hear the growling and groaning of a maelstrom from a neighboring room (including diagonals), which gives them a clue to be careful.

Modify the basic Fountain of Objects game in the ways below to add maelstroms to the game.

### Objectives:

- Add a maelstrom to the small 4x4 game in a location of your choice.
- The player can sense maelstroms by hearing them in adjacent rooms. (“You hear the growling and groaning of a maelstrom nearby.”)
- If a player enters a room with a maelstrom, the player moves one space north and two spaces east, while the maelstrom moves one space south and two spaces west. When the player is moved like this, tell them so. If this would move the player or maelstrom beyond the map's edge, ensure they stay on the map. (Clamp them to the map, wrap around to the other side, or any other strategy.)
- Note: When combined with the Small, Medium, or Large challenge, place one maelstrom into the medium-sized game and two into the large-sized game.

## Boss Battle Amaroks 100 XP

The Uncoded One has also placed amaroks in the caverns to protect the fountain from people like you. Amaroks are giant, rotting, wolf-like creatures that stalk the caverns. When players enter a room with an amarok, they are instantly killed, and the game is over. Players can smell an amarok in any adjacent room (all eight directions), which tells them that an amarok is nearby.

Modify the basic Fountain of Objects game as described below.

### Objectives:

- Amarok locations are up to you. Pick a room to place an amarok aside from the entrance or fountain room in the small 4x4 world.
- When a player is in one of the eight spaces adjacent to an amarok, a message should be displayed when sensing surroundings that indicate that the player can smell the amarok nearby. For example, “You can smell the rotten stench of an amarok in a nearby room.”
- When a player enters a room with an amarok, the player dies and loses the game.
- Note: When combined with the Small, Medium, or Large challenge, place two amaroks in the medium level and three in the large level in locations of your choosing.

## Boss Battle Getting Armed 100 XP

Note: Requires doing the Maelstroms or Amaroks challenge first.

The player brings a bow and several arrows with them into the Caverns. The player can shoot arrows into the rooms around them, and if they hit a monster, they kill it, and it should no longer impact the game.

### Objectives:

- Add the following commands that allow a player to shoot in any of the four directions: shoot north, shoot east, shoot south, and shoot west. When the player shoots in one of the four directions, an arrow is fired into the room in that direction. If a monster is in that room, it is killed and should not affect the game anymore. They can no longer sense it, and it should not affect the player.
- The player only has five arrows and cannot shoot when they are out of arrows. Display the number of arrows the player has when displaying the game's status before asking for their action.

## Boss Battle Getting Help 100 XP

The player should not be left guessing about how to play the game. This challenge requires adding two key elements that make playing the Fountain of Objects easier: introductory text that explains the game and a `help` command that lists all available commands and what they each do.

### Objectives:

- When the game starts, display text that describes the game shown below:
```
You enter the Cavern of Objects, a maze of rooms filled with dangerous pits in search
of the Fountain of Objects.
Light is visible only in the entrance, and no other light is seen anywhere in the caverns.
You must navigate the Caverns with your other senses.
Find the Fountain of Objects, activate it, and return to the entrance.
```

- If you chose to do the Pits challenge, add the following to the description: "Look out for pits. You will feel a breeze if a pit is in an adjacent room. If you enter a room with a pit, you will die."

- If you chose to do the Maelstroms challenge, add the following to the description: "Maelstroms are violent forces of sentient wind. Entering a room with one could transport you to any other location in the caverns. You will be able to hear their growling and groaning in nearby rooms."

- If you chose to do the Amaroks challenge, add the following to the description: "Amaroks roam the caverns. Encountering one is certain death, but you can smell their rotten stench in nearby rooms."

- If you chose to do the Getting Armed challenge, add the following to the description: "You carry with you a bow and a quiver of arrows. You can use them to shoot monsters in the caverns but be warned: you have a limited supply."

- When the player types the command `help`, display all available commands and a short description of what each does. The complete list of commands will depend on what challenges you complete.

## Narrative The Fountain Remade

You scramble through the dark Cavern of Objects, crawling and feeling your way to the Fountain of Objects. The dripping sound that you hear is a giveaway that you have found it. You pull Simula's green gem—the Heart of Object-Oriented Programming—out of your pack and hold it in the palm of your hand, contemplating the journey you have taken to get here. You slide your hand along the Fountain until you find a small recess, just big enough for the Heart to be placed. You slide the green gem in, and the fountain immediately comes to life. The water in the fountain, previously still, suddenly begins churning and overflowing onto the ground around you. You make a hasty escape to the cavern entrance.

Within minutes, water rushes out the entrance and through a thousand other holes in the mountainside, collecting into a raging waterfall down into the valley below. Within days, the newly restored River of Objects will flow to the sea, restoring its life-giving power to the entire island.

With the River of Objects flowing again, the land will become bountiful with objects of every class, interface, and struct imaginable. The island has been saved. You turn your attention toward the scattered islands on the horizon and your final destination beyond: a confrontation with The Uncoded One.
