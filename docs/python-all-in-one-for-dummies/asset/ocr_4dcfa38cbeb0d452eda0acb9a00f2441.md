initial values set in the weights of the individual neurons. You can seed your random number generator to make the random number generator give you the same random numbers each time you run the program. This makes it easier to optimize your performance.

![](bbox=[0.26, 0.19, 0.73, 0.42])

FIGURE 2-6: Results of the two-layer training.

With our first neural network in this chapter, we made a big deal about backpropagation and how it was a fundamental part of neural networks. However, Keras handles backpropagation automatically. If you want to modify how Keras is doing backpropagation, you can change the optimization parameter in the module.compile command (we used ADAM), but the process requires quite a bit of work. When you run your training for the network, you're using the backpropagation algorithm and optimizing this according to the chosen optimization algorithm and loss function specified when compiling the model.

Note that when the binary accuracy reaches 1.00 (in the example run, at epoch 1556), your network is fully trained in this case.

# WHY USE A GUI TO RUN TENSORFLOW?

You'll spend a lot of time coding in text editors to build your models. For simplicity's sake, we exported our data to Excel to produce the graphs in this chapter. Most of the time, we use a Terminal pane, but there is a big advantage to using a computer's full GUI (graphical user interface). desktop to open a Terminal pane for editing. That big advantage is called TensorBoard. TensorBoard is a part of TensorFlow and is available to you in a browser (such as Chrome or Firefox). You point TensorBoard (running in the browser) at your job directory and you can easily do all sorts of visual analysis of your neural network experiments.