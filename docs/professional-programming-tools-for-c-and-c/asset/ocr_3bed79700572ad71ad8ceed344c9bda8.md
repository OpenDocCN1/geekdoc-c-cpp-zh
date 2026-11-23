# Other Profilers

# Very Sleepy (Windows)

+   - The same principles as Gprof except no profiling-specific build required.
+   - Download from http://www.codersnotes.com/sleepy/.
+   - Attaches to any running process.
+   - Run a build of your program that has debug symbols otherwise you get no function names or line numbers.
+   - Attach to your program, then start recording a trace.
+   - It can profile MinGW GCC builds, but you may need to compile with -gdwarf-2 -g for it to see function names.

![](bbox=[0.04, 0.4, 0.92, 0.68])

Figure 5.4. Pictured we see Very Sleepy has started recording a trace - it shows the small window overlaying the game project in the background - and we can stop it when we like.

Very Sleepy lists running processes, and the big advantage is that we can easily start recording profiling data from a program that is already running. I was able to attach it to a game project. We can also interactively pause or stop recording a trace, so that we only record a period of interest to us.