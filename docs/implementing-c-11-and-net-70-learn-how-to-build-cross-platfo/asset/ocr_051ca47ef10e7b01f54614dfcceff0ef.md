# # ML.NET fundamentals

Before we can start talking about the fundamentals of ML.NET, we need to cover the fundamentals of ML. Even though you do not necessarily need to be a data science expert or have a good knowledge of Math in order to be able to use ML.NET, you will still need to understand some basic ML concepts.

At its most basic level, ML is when software is written to automatically adjust its decision-making logic based on the data provided. It is the opposite of the traditional way of enabling software to make decisions, where such functionality is simply hard-coded as conditions by using **if** and **switch** keywords. ML is especially useful for dealing with complex real-world problems where the decision-making logic may need to be adjusted based on ever-evolving sets of data or where such logic is simply too complex to be hard-coded as a bunch of **if** statements.

There are different ML algorithms that have different formulae and internal logic. But all of them share some common characteristics. At the most basic level, the ML model gets initialized with some random numeric parameters internally. These are the parameters that enable the model to produce specific results. Then the process of learning happens by running a specific set of input data against the model in multiple iterations. In each iteration, the formula inside the model is used to adjust the values of those internal parameters based on how different the output results were from the expected result. In the case of unsupervised learning, these parameters are readjusted to improve the way the data items are classified.

What happens inside the model when it adjusts itself to produce better results is known as learning. The process of configuring the learning process is known as training. The accuracy of the final model will then depend on the following factors:

+   - The volume of the data used for training
+   - The diversity of the data points provided
+   - The number of learning iterations
+   - The choice of the learning algorithm
+   - The choice of configuration specific to the algorithm

There are also some trade-offs that need to be made. We cannot apply an infinite set of iterations and use billions of data points to train our model with. There is a limit to how much storage space, CPU, and memory we have. Therefore, our goal should be to make our model accurate enough for the purpose we are building it and not to make it completely flawless.

The accuracy of the model can always be determined during the learning process based on how many of the model's outputs were either correct or close to the