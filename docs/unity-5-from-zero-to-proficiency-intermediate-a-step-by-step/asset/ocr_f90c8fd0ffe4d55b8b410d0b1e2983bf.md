# NAVMESH NAVIGATION

# What is a NavmeshAgent?

It is a component that you can add to an object so that this object can navigate “intelligently” around the scene towards a target while avoiding some obstacles.

# Why do I need to bake the Navmeshes before the NPC can move?

By baking the Navmeshes, Unity computes possible routes that can be used by a Navmesh Agent to reach its destination, accounting for the obstacles. This is done before the scene starts so it doesn’t need to be done while the game runs, hence, keeping performance high for the game.

# Is it possible to bake the scene at run-time?

Unfortunately, this is not possible at present; this being said, you can use NavMesh Obstacles, which means that they will be avoided without the need to bake the scene.