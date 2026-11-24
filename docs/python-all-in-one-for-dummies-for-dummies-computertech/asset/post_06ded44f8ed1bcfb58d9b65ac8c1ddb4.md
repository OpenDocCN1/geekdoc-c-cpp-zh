
## WHY USE A GUI (GRAPHICAL USER INTERFACE) TO RUN TensorFlow?

As you should know by now, you spend a lot of time coding in text editors to build your models. For simplicity’s sake, we exported our data out to Excel to produce the graphs in this chapter. Most of the time, we use our machines in a terminal window, but there is a big advantage to using your computer’s full GUI desktop to open these terminal windows for editing. That big advantage is called TensorBoard. TensorBoard is a part of TensorFlow and is available to you in a browser such as Chrome or Firefox. You point TensorBoard at your job directory and you suddenly can do all sorts of visual analysis of your neural network experiments.

![](img/dcee1ad8be3cf272156328b546ca6285_409_0.png)

FIGURE 2-7: Results of the three-layer training.

You now can see that you have three layers in your neural network. This is one reason why the TensorFlow/Keras software is so powerful. It’s easy to tinker with parameters and make changes.

Notes on our three-layer run: First of all, it converges to a binary accuracy of 1.00 at about epoch 916, much faster than epoch 1556 from our two-layer run. The loss function is less linear than the two-layer run’s.

Just for fun and giggles, we changed the number of neurons to 100 per each of the hidden layers. As expected, it converged to a binary accuracy of 1.00 at epoch 78, much faster than the earlier run! Run your own experiments to get a good feel for the way your results will vary with different parameters, layers, and neuron counts.

Believe it or not, you now understand a great deal about how neural networks and machine learning works. Go forth and train those neurons!

- Teaching a machine to learn something
- How machines learn
- Understand the basics of machine learning
- Using TensorFlow to do machine learning

## Chapter 3

### Doing Machine Learning in Python

What does it mean to learn something? One definition is “the acquisition and mastery of what is already known about something and the extended clarification of meaning of that knowledge.” Another definition is that “learning is a relatively permanent change in a person’s knowledge or behavior due to experience.”

At the current (and most likely for some time in the future) state of machine learning, it is the second definition that best fits with the current state of AI. Our culture has developed algorithms and programs that can learn things about data and about sensory input and apply that knowledge to new situations. However, our machines do not “understand” anything about what they have learned. They have just accumulated data about their inputs and have transformed that input to some kind of output.

However, even if the machine does not “understand” what it has learned, that does not mean that you cannot do some pretty impressive things using these machine-learning techniques that will be discussed in this chapter.

Maybe these techniques that we are developing now may lead the way to something much more impressive in the future.

What does it mean for a machine to learn “something”? We’re going to use the rough idea that if a machine can take inputs and by some process transform those inputs to some useful outputs, then we can say the machine has learned something. This definition has a wide meaning. In writing a simple program to add two numbers you have taught that machine something. It has learned to add two numbers. We’re going to focus in this chapter on machine learning in the sense of the use of algorithms and statistical models that progressively improve their performance on a specific task. If this sounds very much like our neural-network experiments in Chapter 2, you are correct. Machine learning is a lot about neural networks, but it’s also about other sophisticated techniques.

## Learning by Looking for Solutions in All the Wrong Places

One of the real problems with machine learning and AI in general is figuring out how the algorithm can find the best solution. The operative word there is best. How do we know a given solution is best? It is really a matter of setting goals and achieving them (the solution may not be best but maybe just good enough). Some people have compared the problem of finding the “best” solution to that of a person wandering around on a foggy day trying to find the highest mountain in the area. You climb up a mountain and get to the top and then proclaim, “I am on the highest mountain.” Well, you are on the highest mountain you can see, but you can’t see through the fog. However, if you define your goal as being on the top of a mountain more than 1,000 feet high, and you are at 1,250 feet, then you have met your goal. This is called a local maxima, and it may or may not be the best maxima available.

In this chapter, most of our goal setting (training the machine) will be done with known solutions to a problem: first training our machine and then applying the training to new, similar examples of the problem.

There are three main types of machine-learning algorithms:

- Supervised learning: This type of algorithm builds a model of data that contains both inputs and outputs. The data is known as training data. This is the kind of machine learning we show in this chapter.

- Unsupervised learning: For this type of algorithm, the data contains only the inputs, and the algorithms look for the structures and patterns in the data.

- Reinforcement learning: This area is concerned with software taking actions based on some kind of cumulative reward. These algorithms do not assume knowledge of an exact mathematical model and are used when exact models are unavailable. This is the most complex area of machine learning, and the one that may bear the most fruit in the future.

With that being said, let's jump into doing machine learning with Python.

## Classifying Clothes with Machine Learning

In this chapter, we use the freely available training Fashion-MNIST (Modified National Institute of Standards and Technology) database that contains 60,000 fashion products from ten categories. It contains data in 28x28 pixel format with 6,000 items in each category. (See Figure 3-1.)

This gives us a really interesting dataset with which to build a TensorFlow/Keras machine-learning application — much more interesting than the standard MNIST machine-learning database that contains only handwritten characters.

![](img/dcee1ad8be3cf272156328b546ca6285_412_0.png)

FIGURE 3-1: A bit of the Fashion-MNIST database.

## Training and Learning with TensorFlow

For this chapter, we are going to once again use TensorFlow/Keras to build some machine-learning examples and look at their results. For more about TensorFlow and Keras, refer to Chapter 2.

Here we use the same five-step approach we used to build layered networks with Keras in Chapter 2. TensorFlow.

- 1. Load and format your data.
- 2. Define your neural network model and layers.
- 3. Compile the model.
- 4. Fit and train your model.
- 5. Evaluate the model.

## Setting Up the Software Environment for this Chapter

Most of the action in this chapter is, as usual, in the command line, because you still have to type code and run software. However, we are going to display some graphics on the screen and use Matplotlib to evaluate what your machine-learning program is doing, so please start a GUI (graphics user interface) if you haven't already. If you are running on a headless Raspberry Pi, either add a keyboard, mouse, and monitor or stop now and bring up VNC (virtual network computer). Think of using your computer monitor as a display on a second computer — the Raspberry Pi, in this case. Many links on the web describe how to do this and how to bring up the GUI on your main computer. We are using VNC on a headless Raspberry Pi in this chapter. Feel free to connect a mouse, keyboard, and a monitor directly to the Raspberry Pi if you want. Figure 3-2 shows the GUI running on the Raspberry Pi (it is actually running on VNC on our Mac, but you can't tell from this image).

A great source for tutorials on setting up the software and connecting the Raspberry Pi are at www.raspberrypi.org.

![](img/dcee1ad8be3cf272156328b546ca6285_413_0.png)

If you are missing some of the libraries that we use in this example, then search the web for how to install them on your specific machine. Every setup is a little different. For example, if you're missing seaborn, then search on "installing seaborn python library on [name of your machine]." If you do a search on seaborn for the Raspberry Pi, then you will find "sudo pip3 install seaborn."
