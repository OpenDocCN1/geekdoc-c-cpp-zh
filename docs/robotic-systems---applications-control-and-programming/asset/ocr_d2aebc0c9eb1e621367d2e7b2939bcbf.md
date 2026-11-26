For simulation and PSe unit testing the PSe-Configurator, the fridge, the static environment (wheelchair, monitor and user) and the robot with its current configuration can be placed in the same 3D scene with the meal tray. Fig. 24 and Fig. 25 show the real scene and the 3D simulation result in comparison.

![](bbox=[0.38, 0.18, 0.61, 0.4])

Fig. 24. Real scene of this PSe

![](bbox=[0.3, 0.44, 0.68, 0.64])

Fig. 25. Simulated scene of this PSe

# 3.5 FRIEND::Process step 5: Task testing

After finishing the configuration of process-structures on all three levels, the planning and execution of a task (PSe) has to be tested. The modularly configured, verified and tested process-structures of lower abstraction (PSe and PSe) are involved in this final process step.

# 3.5.1 Description of the process step

For the purpose of task testing the “Sequencer” is used, which embeds a task planner for process-structures and the PSe-Executor (see Fig. 5). The Sequencer is part of the process-structure-based control architecture MASSIVE mentioned in Section 1. The Sequencer interacts with skill servers, which offer the functionality that has been configured and