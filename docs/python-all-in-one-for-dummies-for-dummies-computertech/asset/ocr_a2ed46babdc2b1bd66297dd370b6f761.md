# AI on a Graphics Card

Graphics cards (see the Nvidia Graphics chip in Figure 4-4) have been an integral part of the PC experience for decades. People often hunt for the latest and greatest graphics card to make their PCs better gaming machines. One thing becomes obvious after a while: Although CPU speed is important, the quality and architecture of the graphics card makes a bigger difference. Why? Because computing high-resolution graphics is computationally expensive, and the way to solve that is to build graphics cards out of computers that were designed to do graphics to share the burden. Thus was born the GPU (graphics processing unit), a specialized computer core that is designed to work with graphics.

![](bbox=[0.203, 0.316, 0.873, 0.596])

FIGURE 4-4: Nvidia 256 Core GPU chip.

Nvidia and others started building graphics cards that had multiple GPUs on them, which dramatically improved video resolution and frame rates in games. One thing to remember is that graphics algorithms are constructed using data structures called matrices (or tensors) that are processed in pipelines.

Wait. Tensors? Matrices? This sounds suspiciously like the kind of data structures we use in AI and machine learning. Because of the way machine learning and deep learning are done and implemented, GPUs have proven to be useful and effective.

Deep learning relies on a number of different types of neural networks, (see Chapter 2) and we train and use these networks by using tensors.

Regardless of the type of neural network used, all the techniques rely on performing complex statistical operations. During the training (learning) operations, a multitude of images or data points are fed to the network and then trained