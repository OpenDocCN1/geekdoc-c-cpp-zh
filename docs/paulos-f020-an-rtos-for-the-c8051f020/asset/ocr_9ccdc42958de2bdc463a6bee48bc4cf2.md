The following RTOS system calls do not receive any parameters:

+   - OS_DEFER (void); // Stops current task and passes control to next task in queue
+   - OS_KILL_IT (void); // Kills a task – sets it waiting forever
+   - OS_RUNNING_TASK_ID(void); // Returns the task number of the currently executing task
+   - OS_SCHECK (void); // Checks if running task's signal bit is set, returns a bit value // of 1 if signal is already present.
+   - OS_WAITP (void); // Waits for end of this task's periodic interval, set by // the OS_PERIODIC command.

The following RTOS system calls do receive parameters:

+   - OS_CREATE_TASK (uchar tasknum, uint taskadd); // Creates a task
+   - OS_INIT_RTOS (uchar blank); // Initialises RTOS variables, parameter blank is not used at all
+   - OS_PERIODIC (uint ticks); // Tasks run periodically every number of ticks
+   - OS_RESUME_TASK (uchar tasknum); // Resumes a task which was previously KILLed
+   - OS_RTOS_GO (uchar prior); // Starts the RTOS with priorities if required
+   - OS_SIGNAL_TASK (uchar tasknum); // Signals a task
+   - OS_WAITI (uchar intnum); // Waits for an event (interrupt) to occur
+   - OS_WAITS (uint ticks); // Waits for a signal within a number of ticks
+   - OS_WAITT (uint ticks); // Waits for a timeout defined by number of ticks

# Brain power

By 2020, wind could provide one-tenth of our planet’s electricity needs. Already today, SKF’s innovative know-how is crucial to running a large proportion of the world’s wind turbines.
Up to 25 % of the generating costs relate to maintenance. These can be reduced dramatically thanks to our systems for on-line condition monitoring and automatic lubrication. We help make it more economical to create cleaner, cheaper energy out of thin air.
By sharing our experience, expertise, and creativity, industries can boost performance beyond expectations. Therefore we need the best employees who can meet this challenge!

The Power of Knowledge Engineering

Plug into The Power of Knowledge Engineering.
Visit us at www.skf.com/knowledge

![](bbox=[0.792, 0.845, 0.892, 0.865])

Click on the ad to read more