```
...: t = np.arange(-12.5, 12.5, 0.1)
...: amplitude = np.sin(t)
...:
...: fig, ax = plt.subplots()
② ...: line, = ax.plot(t, amplitude)
...: for i in range(30):
...:     updated_amp = np.sin(t + i)
...:     line.set_ydata(updated_amp)
...:     fig.canvas.draw()
...:     fig.canvas.flush_events()
...:     time.sleep(0.1)
```

Start by importing NumPy and Matplotlib, as usual, but this time, add the Standard Library's time module ①. The time.sleep() method will let us control the speed of the animation later.

We'll show the animation in the external Qt window, so call the %matplotlib qt magic command. If you're working in Jupyter Notebook, you can use the %matplotlib notebook command to show the animation within the notebook.

Next, reproduce the time (t) and amplitude data from before and then assign the fig and ax variables. To animate plots using a for loop, you need to update the displayed data before each iteration of the loop. Because we're plotting a line, assign a Line variable to the plot ②. Note the comma after line, which indicates that this is a tuple unpacking process.

Start a for loop that runs 30 times. With each loop, shift the time series one second by adding the loop number (i) to the y data using the equation np.sin(t + i). Assign the result to the updated_amp variable. To update the line object prior to plotting, call its set_ydata() method and pass it the updated_amp variable ①.

To update a Figure object that has been altered but not automatically redrawn, call canvas.draw(). Follow this with the canvas_flush_events() method, which clears the plot so that the next iteration can start with a blank screen.

Finish by calling the time.sleep() method and passing it 0.1. This is the number of seconds to suspend program execution. Feel free to play around with this number to see the effect on the animation; the larger the number, the slower it will proceed.

To run the animation, in the console, press ENTER; in Jupyter Notebook, press CTRL-ENTER. To return to inline plotting, remember to use the %matplotlib inline magic command.

You also can accomplish this type of real-time animation by using the pyplot approach. Here's an example in which we continuously update a scatterplot by adding a new point calculated with the quadratic equation. Run it in the Qt console or the Spyder text editor:

```
In [49]: import numpy as np
...: import matplotlib.pyplot as plt
...: %matplotlib qt
...:
...: x = 0
```