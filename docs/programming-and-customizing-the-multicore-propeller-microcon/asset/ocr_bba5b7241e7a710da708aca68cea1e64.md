This may sound horribly complex, but breaking it down into separate problems eases the pain:

+   - First, concentrate on a system that only inspects the product and gives a pass or fail response to each one.
+   - Then, devise a process for discarding units deemed bad while keeping the good.
+   - Build a component whose sole task is to adjust assembly line speed based on a ratio of good versus bad product produced.
+   - Create a system to display production status.
+   - Finally, build a feature that takes human input to change operating parameters.

The task is much easier now. Solve each of these five smaller problems, one at a time, with little or no regard for the others. Each can be a specialized process that focuses most of its energy on the given task.

A multicore device like the Propeller can perform all of these specialized functions in separate processors, each faithfully fulfilling its “simple” duty despite the complexities and timing requirements of the other functions running concurrently. The final system, completely controlled by a single Propeller chip, may use a camera for visual product inspection, solenoids to kick bad units off the assembly line, actuators to adjust the speed, one or more Video Graphics Array (VGA) displays to show system status, and one or more keyboards for user input. All equipment is standard, inexpensive, and readily available.

# Ready to Dive In?

As you follow this chapter’s exercises, keep in mind that every function we have the Propeller perform for us is just an “example process.” We will use simple example processes, like blinking light-emitting diodes (LEDs), to demonstrate an application while focusing on the concepts of Propeller programming.

In place of each example, we could use audio, video, analog-to-digital, or any number of other possible processes, but they would obscure the point. The point is that the concepts in this short chapter serve as building blocks for many types of “processes,” from simple to sophisticated, from single-core to multicore.

The rest of this book will show you fantastic examples of those capabilities, taking full advantage of what the multicore Propeller has to offer. The foundation we build in this chapter will provide you with a strong understanding of the things to come.

# Let’s Get Connected!

Let’s get started by connecting the Propeller and testing it out! You can get a Propeller chip in many different forms to suit your needs (see Fig. 2-2).