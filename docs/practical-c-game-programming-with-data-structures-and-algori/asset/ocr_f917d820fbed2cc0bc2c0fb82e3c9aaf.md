The preceding code snippet illustrates the five steps involved in applying the steering process to character movement. It begins by calculating the movement velocity using the vector from the player to the enemy. If the enemy is close enough, a push-back velocity (vpush) is applied to create distance. The enemy is then moved and rotated to achieve the correct position and orientation. With a clear understanding of BTs and steering and how they guide NPC movement, we can now move on to the practical application of these concepts. In the next section, Demo9b presents a demo project that brings these ideas to life.

# Demo9b: Using an FSM and BT to control the NPC

Demo9b builds upon the foundation of Demo9a adding new elements to enhance the gameplay. In this demo, the player can control the protagonist to move around and attack. Additionally, an NPC is introduced on the battlefield. The NPC leverages a BT to determine its actions, such as remaining in the guard state, going to the player, or attacking the player. Its animation transitions are seamlessly managed using an FSM.

Let's explore a typical gameplay scenario to understand the NPC's behavior. Initially, the NPC remains stationary, observing its surroundings. When the player character enters the NPC's vision range, the NPC transitions into pursuit mode, running toward the player to close the distance and move within attack range to launch an attack. However, if the player character successfully leaves the NPC's vision range, the NPC halts its pursuit and returns to its guard state. This scenario highlights the seamless interaction between the NPC's BT and FSM, creating dynamic and engaging gameplay.

Figure 9.6 illustrates this gameplay scenario, as follows:

![](bbox=[0.13, 0.63, 0.87, 0.8])

Figure 9.6 – NPC decision-making with a BT