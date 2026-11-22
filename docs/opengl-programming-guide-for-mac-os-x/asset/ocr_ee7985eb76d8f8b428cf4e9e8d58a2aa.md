# Figure 10-10 Single-buffered data

![](bbox=[0.176, 0.135, 0.832, 0.343])

To double buffer data, you must supply two sets of data to work on. Note in Figure 10-11 that while the GPU is rendering one frame of data, the CPU processes the next. After the initial startup, neither processing unit is idle. Using the glFinishObject function provided by the fence extension ensures that buffer updating is synchronized.

# Figure 10-11 Double-buffered data

![](bbox=[0.176, 0.485, 0.832, 0.723])