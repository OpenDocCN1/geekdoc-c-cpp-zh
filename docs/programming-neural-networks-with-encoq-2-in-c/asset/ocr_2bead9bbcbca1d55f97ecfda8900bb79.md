# # Chapter 8: More Supervised Training

+   * Introducing the Lunar Lander Example
+   * Supervised Training without Training Sets
+   * Using Genetic Algorithms
+   * Using Simulated Annealing
+   * Genetic Algorithms and Simulated Annealing with Training Sets

So far, the only means by which we trained a neural network has been by using the supervised propagation training methods. In this chapter, we will look at some nonpropagation training techniques. The neural network in this chapter will be trained without a training set. It is still supervised, in that feedback from the neural network’s output is constantly used to help train the neural network. We simply will not supply training data ahead of time.

Two common techniques for this sort of training are simulated annealing and genetic algorithms. Encog provides built-in support for both. The example in this chapter can be trained with either algorithm, and both algorithms will be discussed later in this chapter.

The example in this chapter presents the classic “Lunar Lander” game. This game has been implemented many times and is almost as old as computers themselves. You can read more about the Lunar Lander game on Wikipedia.

http://en.wikipedia.org/wiki/Lunar_Lander_%28computer_game%29

The idea behind most variants of the Lunar Lander game is very similar. The example program presented here works as follows. The lunar lander spacecraft will begin to fall. As it falls, it accelerates. There is a maximum velocity that the lander can reach, which is called the “terminal velocity”. Thrusters can be applied to the lander to slow its descent. However, there is a limited amount of fuel. Once the fuel is exhausted, the lander will simply fall, and nothing can be done.

In this chapter, we are going to teach a neural network to pilot the lander. This is a very simple text-only simulation. The neural network will have only one option available to it. It can either decide to fire the thrusters or not to fire the thrusters. No training data will be created ahead of time. No assumptions will be made about how the neural network should pilot the craft. If we were using training sets, we would be inputting, ahead of time,