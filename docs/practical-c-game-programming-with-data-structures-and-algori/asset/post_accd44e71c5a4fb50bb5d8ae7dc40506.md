
## Technical requirements

Download and open the project via this GitHub URL to open the example projects demonstrated in this chapter in the Knight solution: https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms. The following projects in the Visual Studio solution are used as samples for this chapter:

| Project Name | Description |
|---|---|
| Demo5FPC | Sample code of raylib’s built-in first-person camera |
| Demo53PV | Sample code of implementing a third-person follow-up camera |
| Demo5Ortho | Sample code of a 3D orthogonal project camera |
| Demo5TrkCam | Sample code of a railed camera (camera on a fixed path) |
| Demo5RTS Cam | Sample code of camera navigation in an RTS-style game |
| Demo5MultiCams | Sample code to implement multiple camera viewports on a single device screen |

Table 5.1 – Sample projects used in the chapter

## Camera – how players see the game world

For those new to 3D game development, the first essential step is deciding how players will view the game world onscreen. Imagine an audience in a movie theater: the film uses various cinematic techniques, such as changes in camera angle and distance, to tell its story.

Similarly, designing how scenes are presented in a game is like directing a movie. In 3D game development, the game designer acts as the movie director, orchestrating different perspectives to shape the player’s experience. In larger development teams, a dedicated visual director often uses storyboards to design the camera angles for each scene, creating the desired visual narrative. The following is an example storyboard of a fighting sequence.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_167_0.png)

### Figure 5.1 - A typical video game storyboard for an in-game boss fight event

Some 3D games use a single fixed perspective. For instance, many popular FPS games are played entirely from the player's viewpoint because it's ideal for focusing on aiming and targeting.

Other 3D games utilize multiple perspectives to enrich the story-driven gameplay. In _Nier: Automata_ (first published in 2017) players experience cinematic views while piloting a mech, in a close third-person view with sword combat, and even a top-down perspective during hacking mini-games. Each perspective provides a distinct experience and enhances the game's various gameplay mechanisms.

## Common uses of cameras in video games

In many 2D and 3D games, there are several common types of camera perspectives:

### First-person camera

The first-person camera view simulates the player's perspective from the character's eyes, creating an immersive experience ideal for FPS games and simulations. Notable titles, such as Call of Duty (first published in 2003), Halo (first published in 2001), and Half-Life (first published in 1998), use this view to heighten realism and support precision aiming. It dynamically rotates and moves with the player's actions, ensuring a lifelike and engaging gameplay experience.

The Demo5FPC project implements a first-person view camera, as shown in Figure 5.2:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_168_0.png)

### Figure 5.2 - Knight's built-in first-person view camera

Open and run the project. You can use WASD keys to move yourself inside the scene. Also, you can use the up and down arrow keys or mouse to tilt and rotate the camera, just like players tilt and rotate their heads.

### Third-person camera

The third-person camera positions the view behind and slightly above the player, offering a broad perspective of both the character and their surroundings. It's popular in action-adventure, platformer, and RPG games—such as *The Witcher 3* (2015), *Assassin's Creed* (first released in 2007), and *Uncharted* (first published in 2007)—to enhance situational awareness and highlight character animations. This camera typically follows and rotates around the player for optimal viewing during exploration and interaction.

The Demo53PV project implements a third-person view camera with an automatic follow feature, as shown in Figure 5.3:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_169_0.png)

Open and run the project. You can use the WASD keys to control the player character and observe how the camera smoothly follows the player. You can also use the mouse to rotate the follow-up angle to see the character from different view angles while holding the right mouse button down.

### Top-down camera

The top-down camera provides a bird's-eye view of the game world, allowing players to monitor and control multiple units and structures at once. This fixed, high-angle perspective is crucial for strategic gameplay in real-time strategy (RTS) games, simulation, and multiplayer RPGs, as seen in games such as *StarCraft* and *Age of Empires*. It offers a comprehensive overview of the battlefield, enabling effective management and precise control over large-scale operations.

The Demo5RTS Cam project implements a top-down camera system designed for real-time strategy games, as shown in Figure 5.4:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_170_0.png)

### Figure 5.4 - A top-down camera with a selectable battle unit

Open and run the project. You can use the left mouse button to select and deselect any battle unit (represented as a red cube labeled with the team's name and stats). You can also hold down the right mouse button to rotate the camera and use arrow keys to move the camera around.

### Rail camera

The rail camera follows a predetermined path, guiding the player’s view along a fixed “rail” to enhance cinematic sequences and focus on key gameplay moments. Commonly used in on-rails shooters, racing games, and similar titles, this camera moves alongside or around the player, limiting control to ensure a controlled perspective. Its primary purpose is to direct attention precisely, as seen in games such as Star Fox 64 (1997) and Uncharted, where it heightens the cinematic intensity of action scenes.

The Demo5TrkCam project demonstrates how to control camera movement along a predefined path using waypoints, while keeping the player character in view, as shown in Figure 5.5:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_171_0.png)

### Figure 5.5 - A rail camera moves along the predefined path

Open and run the project. The camera stops at each waypoint (shown as a red box in the scene), allowing the game to set up challenges or trigger storytelling events.

### Fly-through camera

The fly-through camera enables unrestricted movement through the game world, simulating a free-floating perspective. It's commonly used in level editors, and sandbox games (such as Minecraft in spectator mode), allowing users to navigate and inspect environments in detail. Its key advantage is that it isn't tied to any specific character, so it can move and rotate freely, making it ideal for exploration, debugging, and precise scene adjustments.

## Other variations

Besides all the popular camera systems mentioned in the previous subsections, there are several variations of the discussed camera systems. Let's look at them here:

- Cinematic camera: Camera angles and movements are carefully scripted to focus on key events or characters, creating a cinematic feel to enhance immersion and storytelling.
  - Usage: In-game cutscenes and narrative sequences – you can combine rail, top-down, and first- or third-person views by carefully scripting them into a cohesive sequence.
  - Purpose: Designed to emulate real-world cinematography, it may use predefined paths, angles, and zooms to enhance the storytelling experience.
- Orbiting camera: The player can control the camera's angle and distance to view the object or character from multiple perspectives.
  - Usage: In games with detailed character or object interaction (such as The Sims; first released in 2000), or games that require close inspection of objects or environments.
  - Purpose: The camera orbits around a fixed point, typically the player character or an object of interest. It's useful for creating dynamic views of a scene.
- Over-the-shoulder camera: This is a special first-person-view-like camera but is often used to improve aiming or combat focus while still showing part of the character onscreen.
  - Usage: Tactical shooters and narrative-driven games (such as Resident Evil 4; re-released in 2005).
  - Purpose: A variation of the third-person camera where the camera is positioned directly behind and slightly above the player's shoulder. This camera provides a more intimate and detailed view of the character's surroundings.
