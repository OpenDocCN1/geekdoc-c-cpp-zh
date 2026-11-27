configuration of the cellular automaton at that time. The passing of each time quanta causes the states of all the cells to change (according to the cellular automaton's rule) and a new configuration describes the cellular automaton at that instant in time.

The CA expresses a 2-dimensional array(d) representing geographic direction (x,y). The simulation models mobile systems that are capable of moving only “wheels on the ground.” There is no vertical component (z) to their movement. The cells (S) of the automaton comprise a 7x7 grid which has a total of 49 possible location states. The neighborhood vector (N) is made up of 4 possible cells at the North, East, South, West sides of the cell under analysis. The area of local rules are as follows:

# Rules of CA behavior

+   1. There is a central clock.
+   2. Time only flows in one direction - forward.

# Rules of Mobile System Behavior

+   1. Mobile Systems can only do one activity at each time tick:
+      a. Start
+      b. GoToSleep
+      c. FindObject
+      d. Walk
+      e. Turn
+      f. Lose Agent
+      g. Receive Agent
+   2. Mobile Systems can only turn 90 degrees in one time tick.
+   3. A mobile system cannot revisit a node that it has already visited - unless the system is in “Fallback” mode and the already-visited node is the just-prior node.
+   4. Only one mobile system at a time may occupy a node.
+   5. A mobile system will go to “Fallback” state on the 4th time tick after it has turned a complete circle (4 turns in 4 consecutive time ticks) and has not been able to move out of its current node.
+   6. A mobile system will “go to sleep” on the 4th time tick after it has turned a complete circle in the “Fallback” mode (4 turns in 4 consecutive time ticks) and has not been able to move out of its current node to its “origin” node (the node it occupied right before it moved to its current node.)
+   7. Each Mobile System starts the simulation with one assigned Agent.
+   8. Mobile Systems possess the attribute of “handedness” (left or right) - when a mobile system turns, it will turn in the direction as specified by its “handedness” setting.
+   9. Mobile Systems “find” a ball by stepping into a cell that contains a ball.
+   10. Mobile Systems walk a self-selected path using the DFS algorithm.

# Rules of Agent Behavior

+   1. Agents can only do one activity at each time tick:
+      a. DoNothing
+      b. GoToSleep
+      c. FindObject
+      d. Jump
+   2. When a mobile system dies so also does its agent.

+   3. An agent is assigned a particular colored ball (red, blue, green) to find.
+   4. It can only “find” that one ball.
+   5. The agent “checks” if the ball is in the cell during the same time tick that the mobile system has moved into a new cell.
+   6. After the agent finds its ball, it goes to sleep.
+   7. A different agent who is still active (has not found it’s ball) can jump to a mobile system with a “sleeping” agent.
+   8. A different agent who is still active (has not found it’s ball) can jump to a mobile system without an agent.
+   9. A “jumping” agent may only leave one mobile system and arrive at another mobile system in one time tick. (The mobile system will “wake up” in the next time tick.)

# 4.2. Depth First Search (DFS) Description

DFS is an algorithm for traversing a graph. It was described in the 19th century by Charles Pierre Trémaux, a French mathematician [12]. In the algorithm, the search begins at some arbitrary node of the graph and “walks” or explores down as far as possible along every branch before backtracking. When an obstacle is encountered or the branch ends, one “falls back” to the next higher node and selects another node/branch down which to explore. In other words, the algorithm visits children nodes before it visits sibling nodes [12]. It’s order of complexity is defined as $\Theta(|V|+|E|)$, where V is the number of vertices (or nodes) in the graph, and E is the number of edges. As an actor “walks” a graph using the DFS algorithm, the DFS order of complexity represents the fact that the actor must make decisions at each node about where to go next.

# 4.3. Scenario Design Description

The mobile agent/mobile platform simulation is modeled after a real-world case study using mobile agents running atop real robots who walked a graph taped on a floor in a real building. The real-world scenario forced the agent/robot teams to interact with an uncertain environment that included each other, temperature and changing light conditions based on the position of the sun. The advantages of this approach are that the agent/robot pairs interacted with and potentially overcame unexpected conditions just like software and hardware must do once they are deployed in real-time, real-world systems. Metrics collected in this environment are more realistically descriptive to what would be experienced at actual deployment. The simulation includes the causal factors of the real-life case study. It allows expansion of the study to include questions that might prove too arduous and time-consuming to be studied with the real robots.

In this case study, we wanted to examine the Keenit™ metric as it captured simple graph traversal activity in order to better understand the aspects of complexity that the metric describes. Since the agent/platform pairs represent actual entities who must move “wheels on the ground” in linear time, our hypothesis was that the agent/platform pairs would