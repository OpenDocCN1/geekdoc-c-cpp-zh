
## Building a Role-Playing Game

I chose to create a complete RPG for this book because no other subject digs deeper into the depths of game programming than a real RPG with all of the functionality you expect from this genre. Since I come from the old school of gaming, I am still fond of classics such as Ultima VII: The Black Gate. There’s an open source engine called Exult Ultima7 Engine (shown in Figure 1.4) that uses the original Ultima VII artwork and data files and recreates the gameplay, with complete game editors included. Download and play it from http://exult.sourceforge.net.

My second choice was a game based on Star Trek, but there are the obvious copyright problems when using a TV show as the basis for a game. If you really love some subject such as Star Trek, then I encourage you to go ahead and write a game about that subject and then give it away to your friends. The learning

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_33_0.png)

Figure 1.4 Exult Ultima7 Engine. (Linux version shown here.)

experience is enhanced when you are working on a game about a subject that you really enjoy and that has a lot of texture, with a huge background story surrounding it. The RPG we will build as an overall learning experience is called Dungeon Crawler and takes place in medieval Ireland, complete with ancient Celtic history and myth as background material for our game. We’ll be building this game while learning important new skills in each new chapter.

## The Dungeon

The story in our Dungeon Crawler game does not include just fantasy creatures as you might find in some RPGs (vampires, skeletons, werewolves, giant snakes, giant spiders, dragons, and the like)—there will be some creatures like this to make the gameplay as fun and engaging as possible. There may also be some human characters to fight against as well as interact with as NPCs—namely, vendors in the “spawn town” where you can go to sell loot and buy new gear. Figure 1.5 shows some of the monster sprites we have available for the game, courtesy of Reiner Prokein. While fantasy characters are a lot of fun to kill in most RPGs, and Dungeon Crawler has a lot of creatures to fight, this game also features some human characters that your player will encounter.

### Note

> The images shown here for the Dungeon Crawler game were created by Reiner “Tiles” Prokein, who makes them freely available with no strings attached. You may browse Reiner’s sprites and tiles at www.reinertileset.de.

## Describing the Player’s Character

The most robust RPGs usually allow the player to create a custom character to play, although in recent years this has taken a backseat to hack-and-slash games like Baldur’s Gate (which is okay because it introduces another type of gamer to

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_34_0.png)

Figure 1.5 Assortment of monster sprites available for our game.

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_35_0.png)

Figure 1.6 Baldur's Gate.

the great fun had with an RPG and gives the type of person who would not normally play an RPG a glimpse into a bigger world). (See Figure 1.6.) Baldur's Gate most certainly does let you create a character, but it's less robust than a traditional RPG system, because it is intended to be more of a “hack & slash” type of game.

Blizzard's Diablo series may also (arguably) fall into the category of “hack & slash” game like the Baldur's Gate series. See Figure 1.7.

These provide a glimpse of the type of game that you have an opportunity to create in this book. Of course, you can tweak and modify the game to suit your own imagination, and you will have the technical know-how after reading this book to do just that. We'll be going over the game engine for Dungeon Crawler step by step, and will develop the game in each new chapter, but the complete game with quests and goals is up to you!

I am taking this game in a slightly different direction and following a real-world scenario, as you might find in the Ultima and Legend of Zelda series. There are a lot of human characters in Dungeon Crawler (as you learn in the next few

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_36_0.png)

Figure 1.7 Diablo III.

chapters), and the player can choose from several character classes. Good *non-player characters (NPCs)* also help the player to successfully complete the game’s primary quest chain and sub-quests. In our game, we will allow the player to create a custom character based on several character classes, as shown in Figure 1.8. Some possible classes include:

| Class | Description |
|---|---|
| Warrior | Strong melee fighter with powerful weapons and plate armor |
| Paladin | Balanced melee fighter who wears plate armor and heals himself |
| Hunter | Dexterous ranged fighter who wears leather armor |
| Mage | Powerful magic user who wears cloth and wields a staff |

### Tip

You will be able to define your own character classes using the character editor in Chapter 10, “Creating Characters and Monsters.”

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_37_0.png)

Figure 1.8 Some of the character class sprites available for our game.

## Adventure Game or Dungeon Crawler?

Two types of classic RPGs exist in my opinion: adventure games and dungeon crawlers. The typical dungeon crawler is made up of a spawn or home town where you can equip your character (purchase weapons, armor, and so on) using the treasure you find in the dungeon, which is usually made up of many levels and driving deep into the Earth, and is often portrayed as a gold mine that became infested with evil creatures. The standard of the genre is widely considered to be the classic game Rogue, shown in Figure 1.9. While you are killing bad guys (represented as little ASCII characters like #, %, &, &), your experience is going up and you are finding gold. As your experience goes up, your skills go up as well, and this is reflected by your character's level. A level-20 warrior, for instance, can dispatch level-5 skeleton archers with the back of his hand, so to speak, while a level-18 fire dragon poses a serious threat! This type of game is typically very simple in concept, lacking any serious storyline or plot—hence the term dungeon crawler or dungeon hack. Diablo and Dungeon Siege epitomize this type of game.

The other type of RPG, the adventure game, usually takes place on the surface rather than in a dungeon or underground mine and often involves a deeper storyline with quests to challenge the player. This game allows the player's character to gain experience, weapons, and special items, such as armor, amulets, magic rings, and so on. Although the main quest of an adventure RPG might be very difficult, sub-quests allow the player's character to reach a level sufficient to beat the game's main quest. Sub-quests offer plenty of opportunity for a creative game designer to insert fascinating stories and interactions with NPCs. Ultima VII is a good example of this type of game. (This type of RPG is the focus of Visual Basic Game Programming for Teens, 3rd Edition.)

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_38_0.png)

Figure 1.9 Rogue defined the RPG genre in the ancient days of computer gaming.

We will be building a dungeon level editor just for this game, entirely from scratch, beginning in Chapter 6, “Creating the Dungeon Editor.” Additional game editors will be featured in later chapters: a character editor in Chapter 10, and an item editor in Chapter 13.

## LEVEL UP!

This chapter introduced you to the main concepts you’ll be learning about in upcoming chapters from a high-level point of view. In later chapters, you will learn how to take the first step toward writing games with Visual C# by creating your first Visual C# project and delving into Forms-based GDI+ graphics programming. This chapter was short on details but long on ideas, presenting a glimpse of the Dungeon Crawler game, an RPG that you create while following along with this book. The remaining chapters in Part I will teach you how to use the Graphics namespace of the .NET Framework to draw bitmaps and animate sprites with an introduction to GDI+ graphics programming, and the foundational code that will be needed for the game.
