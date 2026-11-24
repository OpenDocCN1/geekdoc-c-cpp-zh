the System Counter via their CNT register to perform timing calculations and accurate delays. The System Counter is not a mutually exclusive resource; every cog can read it simultaneously.

> Information: We use the System Counter in nearly every exercise in the next chapter.

**Counter Modules and Video Generators** These are some of the Propeller's secret weapons. Each cog contains two counter modules and one video generator. They are simple state-machines that perform operations in parallel with the cogs that contain them.

Using its video generator, a cog can display graphics and text on a TV or computer monitor display. Using its counter modules, possibly in concert with software objects, a cog can perform functions that might require dedicated hardware in other systems, such as measuring pulses, frequency, duty cycle, or signal decay, or performing delta-sigma A/D and duty-modulated D/A conversion.

> Information: We put these powerful state-machines to good use in later chapters.

# Summary

We learned what multicore is about and why it’s important. We also explored our multicore hardware in preparation for the journey ahead. The next chapter will apply this hardware a step at a time while teaching simple problem-solving and multicore programming techniques.

# Exercises

To further your learning experience, we recommend trying the following exercises on your own:

+   1 Carefully consider opportunities for multicore devices. How could a self-propelled robot be enhanced using multicore? What if it had multiple legs and arms?
+   2 Think about ways humans exhibit multicore traits. Yes, we have only one “mind,” but what about our heart beating and our lungs pumping while we are busy thinking about this? What about “learned” reflexes? Keep this in mind when applying multicore hardware to future applications.