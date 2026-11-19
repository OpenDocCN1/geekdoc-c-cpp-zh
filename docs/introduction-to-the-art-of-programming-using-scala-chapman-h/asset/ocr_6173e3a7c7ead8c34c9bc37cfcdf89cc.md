# 34.4.3 Projects

Any of the projects can be reworked so that they employ actor parallelism. The descriptions here list some different approaches you might consider using, based on which project you have been developing.

+   1. In the MUD project, it is possible to convert all of the major mutable entities in the game over to use actors. This includes not only characters, but rooms as well. All actions that occur in the MUD turn into messages. The advantage of doing this is that players can have their actions happen in parallel and the system will scale to take advantage of many threads, without you, as the programmer, having to worry about synchronization on the mutable data.
+   
+   There should also be an actor that acts as a timer for actions that are not motivated by the players. That actor could include a priority queue of actions, or it could simply run through and send messages to all the various non-player characters telling them that they should perform their action. You have a bit of flexibility in the details. As long as you follow the general rule that you never allow two actors to have access to the same mutable data.

+   2. The actor model can be used as an alternate way of organizing the processing in the web spider. You will have actor types for reading pages, parsing pages, storing pages, etc. You can also use actors for the queues for handling requests for new pages to work on.

+   3. Graphical games can also be parallelized using the actor model. Here again you have to make certain that all mutable data in contained inside of actors that oversee access to them. One significant limitation in doing this for a graphical game is that the graphics themselves are still a single-threaded bottleneck. As such, the benefit you see will depend a lot on the style of the game and whether there is a significant amount of processing that happens outside of the graphics.

+   4. Elements of the math worksheet can also be converted to actors to allow parallel processing. Some care must be taken to make sure that requests for information from different places do not lead to the revised system doing more work than is needed.

+   5. All the mutable elements of a Photoshop® project can be converted to actors. Any filters or other processing that requires significant resources can also be moved into actors to take full advantage of parallelism.

+   6. This chapter showed a simulation built on the concept of actors. If you have been writing the simulation workbench, you can put this or other simulations into place that are also based on actors.