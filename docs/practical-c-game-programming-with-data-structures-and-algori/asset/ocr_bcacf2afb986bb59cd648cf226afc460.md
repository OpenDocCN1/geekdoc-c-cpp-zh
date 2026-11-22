For example, in the Unity game engine, the user creates and edits GameObject instances, which are analogous to Knight’s SceneActor. Both gameplay logic components and rendering components can be attached to the same GameObject. To handle the earlier terrain example with this approach, you could implement a TerrainLogicComponent to manage gameplay logic for the terrain and attach it alongside a QuadTreeTerrainComponent, SkyboxComponent, and Particle Component to the same SceneActor representing the terrain (see Figure 11.2).

As for which approach is better, it ultimately depends on the specific needs of your game design. In the demo game from Chapter 2, we used the independent Entity list approach. However, you are encouraged to experiment by modifying the Chapter 2 sample projects to implement game logic using Component instead, so you can compare the differences for yourself.

Use the Entity list or a separate Component object to expand gameplay functionality and avoid mixing gameplay logic into your rendering components. This will better prepare you for the increasing complexities of advanced game development.

# Looking forward

Now that you have a solid foundation, what do you envision for yourself in the next step of your journey? In this section, we’ll discuss resources that you can use to sharpen your expertise in what you’ve learned so far. We’ll also delve into strategies to bolster continuous learning in your game development journey.

# Expanding your knowledge: Becoming an expert

Expertise is built on continuous learning and practical experience. Consider revisiting key topics with a deeper focus — experiment with optimizing data structures further, and explore advanced algorithms that can push the boundaries of performance in your games. Here are a few suggestions for how to further your expertise:

+   • Deep dive into advanced algorithms: While you have learned all sorts of building blocks of video game programming, challenge yourself with more complex algorithms, such as advanced search techniques, optimization methods, and real-time procedural generation. Engage with academic papers, open source projects, and community forums to see how these concepts are evolving in the industry. The following resources offer solid starting points for deepening your knowledge of advanced data structures and algorithms in C++:

+   • W3 Schools (https://www.w3schools.com/cpp/cpp_data_structures.asp): This site provides a quick tutorial of frequently used data structures supported by the C++ standard template library.