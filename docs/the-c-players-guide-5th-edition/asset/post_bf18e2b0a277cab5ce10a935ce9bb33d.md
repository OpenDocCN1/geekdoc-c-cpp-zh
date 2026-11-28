
## Boss Battle Expansion: Vin Fletcher 200 XP

The True Programmer does not have to fight the Uncoded One alone! The hero party can have other heroes (companions) that should each get their turn to fight. In this challenge, we will add our favorite arrow maker, Vin Fletcher, to the game. This challenge will also add in the possibility for an attack to sometimes miss.

### Objectives:

- When an attack generates attack data, it must also include a probability of success. 0 is guaranteed failure, 1 is guaranteed success, 0.5 is 50/50, etc.
- Modify your attack action to account for the possibility of missing. If an attack misses, don't damage the target and instead report that the attack missed. For example, "VIN FLETCHER MISSED!"
- Create a new character type to represent Vin Fletcher. He starts with 15 HP. If you did the Gear challenge, Vin should have the same standard punch attack the True Programmer has and equip him with a Vin's Bow gear with an attack called quick shot that deals 3 damage but only succeeds 50% of the time. If you did not do the Gear challenge, give Vin quick shot as his standard attack.

## Boss Battle Expansion: Attack Modifiers 200 XP

An attack modifier is a character attribute that adjusts attacks involving them. We will make only defensive attack modifiers for this challenge, which apply when a character is on the receiving end of an attack. You can add offensive attack modifiers as a part of the Making It Yours challenge. Attack modifiers are applied when an attack action is being resolved. An attack modifier takes the current attack data as input and produces new, potentially altered attack data. For example, it could reduce the damage done (a resistance to the attack) or increase it (a weakness to the attack). This challenge will add a new monster type with resistance to all attacks, reducing incoming damage by 1.

### Objectives:

- The game must be able to represent attack modifiers. Attack modifiers take attack data as an input and produce new attack data as a result, possibly tweaking the attack data in the process. Attack modifiers also have names.
- All characters should be able to have a defensive attack modifier.
- When performing an attack, see if the target character has a defensive attack modifier before delivering damage to the target. If it does, allow the modifier to manipulate the attack data and use the modified results instead.
- When attack modifiers adjust damage, they should report that they changed the damage and by how much. For example, "STONE ARMOR reduced the attack by 1 point."
- The game must support a new stone amarok character. Stone amaroks have 4 HP and a standard bite attack that deals 1 damage. They also have a defensive attack modifier called stone armor that reduces all attacks by 1 damage. If your heroes still only have a 1-point punch attack, change something so that the heroes can survive an encounter with stone amaroks.
- Add a battle that includes two stone amaroks as monsters.

## Boss Battle Expansion: Damage Types 200 XP

Requires that you have done Attack Modifiers.

Attacks should have a damage type that may affect how it works. For now, our damage types must include at least normal and decoding, but you can add additional damage types (such as fire or ice) if you want. The damage type primarily adds flavor to the game but also leads to additional game mechanics. For example, we will give the True Programmer a defensive attack modifier called Object Sight, which gives the character resistance to decoding damage.

### Objectives:

- Attack data should include a damage type. You are free to define any damage types that you think make sense, but include the damage types of normal (or similar) and decoding. Hint: An enumeration might be a good choice for this.
- Have each attack use one of these types when producing damage data. Use whatever damage types you wish, but make The Uncoded One's unraveling attack be decoding damage.
- Give the True Programmer character a defensive attack modifier called Object Sight that reduces decoding damage by 2.
- Increase the unraveling attack to deal 0 to 4 damage randomly, instead of 0 to 2, ensuring that this attack is the single most powerful attack in the game (but one that the hero has resistance to).

| | Boss Battle | Expansion: Making it Yours | 50 to 400 XP |
|---|---|---|---|

This is perhaps the most exciting challenge: the one where you get to do whatever you want to the game.

This challenge is also repeatable. If you'd rather make four of your own enhancements instead of the other challenges listed above, go for it.

Use your best judgment when awarding yourself XP, comparing what you've chosen with the other challenges here.

The possibilities are limitless, but here are some ideas:

- More heroes. You could add Mylara and Skorin, whose gear (or standard attack) is the Cannon of Consolas, which deals 1 damage most of the time, 2 damage every multiple of 3 or 5, and 5 damage every multiple of 3 and 5. (This adds some continuity from the early part of the book.)
- Add more item types. Maybe Simula's soup is a full heal, restoring HP to its maximum.
- Add offensive attack modifiers.
- Let characters equip more than one piece of gear.
- Let gear provide offensive and defensive attack modifiers. (A Binary Helm that reduces all damage done by 1 when equipped, for example.)
- Experience Points. As heroes defeat monsters, give them XP to track their accomplishments.
- More monster types.
- Add attack side effects, which allow an attack to run other logic when an attack happens. Maybe a Shadow Octopoid with a grapple attack that has a chance of stealing equipped gear.
- Load levels from a file instead of hardcoding them in the game.
- Display a small indicator in the status display that gives you a warning if a character is close to death. Perhaps a yellow [!] if the character is under 25% and a red [!] if the character is under 10%.
- Allow characters to taunt their enemies with messages like the Uncoded One saying <<THE UNRAVELLING OF ALL THINGS IS INEVITABLE>> and a skeleton saying, “We will repel your spineless assault!”
- Allow characters to have temporary effects applied to them. For example, a poison effect that deals 1 damage per turn for three turns.
- Strip out all C# Player's Guide-specific elements and re-theme the game into your own creation.

## Boss Battle

Depending on the challenges you completed, the game is likely not very balanced anymore. Either the heroes or the monsters win all the time. Without changing logic and mechanics, adjust things like potion counts, attack strengths and probabilities, the number of battles and monsters they contain to produce a version of the game where if you play wisely, you are likely to win, but if you play poorly, you will lose.

### Objectives:

- Tweak aspects of the game (no need to write new logic, just change parameters and character counts, etc.) until you have something challenging and fun.
- Do what you can to ensure that The Uncoded One feels formidable.

## Narrative

### The True Programmer

You slice your sword through the smoky form of the Uncoded One for the last time. It begins to disintegrate, binary streams flowing out of it until it bursts apart in a dazzling blue light. You have done it. You have defeated the Uncoded One.

You step out of the cave's entrance and back onto the slopes of the volcano as ash falls like snow from the sky. Your allies have turned the tide of the battle against the Uncoded One's minions, and they surge through their final ranks as the remnants begin to scatter in retreat. You and your allies have saved these realms from the grasp of the Uncoded One.

As the sun sets, alighting the ash cloud in a crimson glow, you meet up with your old friends to celebrate with a feast. They're all there. Vin Fletcher with his arrows. Simula with her soups. Mylara and Skorin, with an improved cannon that helped break the Uncoded One's lines during the battle. Everyone else that you met as you voyaged through the Realms.

As the feast begins to wind down—and after you have had three full bowls of stew—Simula speaks to you. “You have shown that you are, without question, a True Programmer. To me. To us. To the Uncoded One. The power of Programming can return to these islands once again. But tell me, brave Programmer, what will you do next?”

You take a slow, deep breath as you ponder the question before you respond.
