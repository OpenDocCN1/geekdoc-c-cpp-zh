![](bbox=[0.28, 0.105, 0.715, 0.335])

FIGURE 6.5
A BSP superstep.

The example code below represents an extremely simplified BSP program. It computes temperatures at a given point in a grid from the neighboring temperatures. The grid points are divided among the processes, as shown in Figure 6.6. The code computes the values for all of the points in the process's assigned portion of the array and then exchanges information about temperatures at its array boundaries with other processes. At the end of each iteration, the processes synchronize through a barrier call to ensure that all of the processes have successfully exchanged boundary temperature data before proceeding to the next step. It is worth noting that this example is extremely simplified, and the complexity in the *compute_temp()* and *exchange_boundary_temps()* functions should not be overlooked.

![](bbox=[0.335, 0.625, 0.66, 0.85])

FIGURE 6.6
Example division of grid points among processes in the BSP temperature program.