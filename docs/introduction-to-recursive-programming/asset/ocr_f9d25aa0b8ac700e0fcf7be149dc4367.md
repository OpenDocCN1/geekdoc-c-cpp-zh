![](bbox=[0.126, 0.096, 0.873, 0.532])

Figure 9.7 Decomposition of the water treatment plants puzzle when modeling the water flow between cities.

Therefore, we can model a way to discharge the water into the river as a string of length n − 1 containing only these characters. The only restriction that affects the water flow is that a city cannot send its water to both of its neighbors. Thus, the goal of the problem is to find all of the strings in which substring “LR” does not appear.

The size of the problem is clearly n. Let f(n) represent the solution. If there is one city then its plant must discharge its water. Thus, f(1) = 1. If there are two cities there are three possibilities associated with a string of size 1 that contains any of the three characters. Therefore, f(2) = 3. Observe that if both plants work they will discharge the water of their cities. However, if either of the two plants does not work, then it will send the water to its neighboring city’s plant.

Figure 9.7 illustrates a decomposition of the problem that leads to an algorithm based on multiple recursion. At first, the total number of