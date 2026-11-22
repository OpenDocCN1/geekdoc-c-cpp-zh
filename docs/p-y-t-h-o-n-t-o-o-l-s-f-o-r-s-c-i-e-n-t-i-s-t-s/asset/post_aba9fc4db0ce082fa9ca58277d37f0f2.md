
With DataFrames, you have the equivalent of an Excel spreadsheet or SQL table in Python. DataFrames, however, tend to be faster, easier to use, and more powerful because they’re an integral part of the Python and NumPy ecosystems.

The pandas library is one of the most important for scientists, who, as the old joke goes, spend 80 percent of their time finding and preparing data and the other 20 percent complaining about it. Mastering pandas is therefore essential, and you’ll get a good start in Chapter 20, which covers some of the basics.

NOTE Other libraries are beginning to challenge pandas by preserving its simplicity while addressing some of its efficiency issues such as the inability to scale projects through use of multicore processing, GPU processing, or cluster computing. Modin provides full drop-in replacement for pandas, letting you use pandas with more access to optimizations. Vaex (https://vaex.io/) helps you to explore and visualize large datasets on normal hardware by using efficient lazy evaluation and clever memory mapping. Dask (https://dask.org/) implements many of the same methods of pandas and offers more functionality than Modin or Vaex. Dask is more complex to use but helps you handle huge datasets and use computer clusters for improved processing speeds.

## A General Machine Learning Library: scikit-learn

Part of data analysis is the construction and validation of *predictive models* that use known results to forecast future outcomes or explain past behaviors. This falls under the category of *machine learning*, itself a category of artificial intelligence (Figure 15-2). Machine learning deals with methods for pattern recognition in datasets, making it possible for machine learning algorithms to improve automatically through experience. These algorithms build *supervised* models based on training data, and *unsupervised* models, in which the model “discovers” patterns on its own. The algorithms can use these models to make decisions without being explicitly programmed to do so.

The open source scikit-learn library is built on NumPy, SciPy, and Matplotlib. Considered the premier general-purpose machine learning toolkit for Python programmers, scikit-learn has been critical for enabling Python to be a productive data science tool. Preinstalled on Anaconda, scikit-learn is also easy to use, making it a great entry point to machine learning.

![](img/3b0a354c7b79ca72ad906e36596b24ff_438_0.png)

## Artificial intelligence

Figure 15-2: Some of the branches of artificial intelligence

As shown in Figure 15-3, the scikit-learn library includes packages for predictive data analysis, including classification (support for vector machines, random forests, nearest neighbors, and so on), regression, clustering (k-means, spectral, and so forth), dimensionality reduction (principal component analysis, matrix factorization, feature selection, and more), preprocessing (feature extraction and normalization), and model selection (metrics, cross-validation, and grid search). Both supervised and unsupervised methods are addressed. You can get a feel for how scikit-learn works in Chapter 20.

![](img/3b0a354c7b79ca72ad906e36596b24ff_439_0.png)

![](img/3b0a354c7b79ca72ad906e36596b24ff_439_1.png)

Figure 15-3: Examples of regression, classification, and clustering analysis using scikit-learn (courtesy of https://scikit-learn.org/)

Complementing scikit-learn is a library called statsmodels (https://www.statsmodels.org/), which contains algorithms for classical statistics and economics. Whereas scikit-learn is more concerned with predictions, statsmodels is more about statistical inference, p-values, and uncertainty estimates.

## The Deep Learning Frameworks

Deep learning is a branch of machine learning that goes beyond the methods incorporated in scikit-learn. Rather than modify parameters of a fixed model through structured training sets intended for learning, deep learning networks are capable of learning unsupervised from data that is unstructured or unlabeled. Thus, deep learning systems imitate the nonlinear workings of the human brain in processing data and creating patterns for use in decision making.

The best-known of these systems are referred to as artificial neural networks (ANNs). These networks generally require very complex mathematical operations with millions to billions of parameters and are only possible thanks to the speed and efficiency of graphics processing units (GPUs) developed for videogames. Example applications include self-driving cars and Google Translate.

Python libraries designed for deep learning are referred to as deep learning _frameworks_. These interfaces abstract away the details of the underlying algorithms, allowing you to define models quickly and easily using collections of prebuilt and optimized components. Of the many frameworks available, three dominate: TensorFlow, Keras, and PyTorch.

Although these three systems are still evolving, they already have good documentation, training sets, tutorials, and support, and you can count on all three to provide robust deep learning solutions.

## TensorFlow

The oldest, most popular deep learning framework for Python is an open source library called _TensorFlow_. Created by Google to support its large-scale applications, TensorFlow is an end-to-end platform for multiple machine learning tasks. Thanks to its large user base, good documentation, and ability to run on all major operating systems, TensorFlow is popular in industry and academia, across a variety of domains. You can find many articles on the web to help you implement solutions to complex problems. You can also complete a certification program online.

TensorFlow is very powerful and can handle large datasets efficiently by distributing the computations across hundreds of multi-GPU servers. It provides lots of functionality, including a tool called _TensorBoard_ that helps you to create beautiful visualizations that are easy to understand and from which you can derive useful analytics.

## Keras

Although TensorFlow is well documented and comes with walkthroughs to guide you, it’s still considered one of the most challenging deep learning frameworks, with an intricate interface and a steep learning curve. Fortunately, François Chollet, a Google engineer, has written another library, _Keras_, that acts as an interface for TensorFlow. Although it’s now part of TensorFlow’s core application programming interface (API), you can also use Keras in a stand-alone manner.

Like TensorFlow, Keras is open source and works on all platforms. Unlike TensorFlow, Keras is written in Python, which makes it more user friendly. Designed for quick prototyping and fast experimentation on smaller datasets, its lightweight, simplistic interface takes a minimalist approach, making it easy to construct neural networks that can work with TensorFlow. And because Keras can act as a wrapper, you can always “drop down” into TensorFlow when you need to use a feature not included in Keras’s simpler interface.

Keras runs seamlessly on both CPUs and GPUs. It is primarily used for classification, speech recognition, and text generation, summarization, and tagging. By minimizing actions and making models easy to understand, Keras is a great deep learning tool for beginners.

## PyTorch

PyTorch, developed by Facebook's AI Research Lab, is a direct competitor to TensorFlow. PyTorch works on all platforms and has recently incorporated Caffe, a popular deep learning framework developed at Berkeley and geared toward the image processing field. PyTorch comes preinstalled on Anaconda.

PyTorch is becoming the preferred framework for academic research, though it's still widely used among industry giants such as Facebook, Microsoft, and Wells Fargo. It excels at prototyping and is great for projects that have more of a non-production implementation. Among its strengths are flexibility, debugging capabilities, and short training durations.

Unlike TensorFlow, PyTorch is described as feeling more "native" to Python, making it easy to develop and implement machine learning models. Its syntax and application are very Pythonic, and it integrates seamlessly with essential libraries like NumPy. Although Keras seems to hold the upper hand with respect to ease of use, especially for those new to deep learning, PyTorch is faster, more flexible, and has better memory optimization.

Another strength of PyTorch is debugging. Keras hides a lot of the nitty-gritty details of building a neural network through encapsulation into various functions. This means that you can build an artificial neural network with only a few lines of code. With PyTorch, you need to specify a lot more details explicitly in your code; thus, finding an error becomes a much simpler task. It's also simpler to change weights, biases, and network layers and rerun the model.

Overall, PyTorch is considered easier to use than TensorFlow, but harder to use than Keras. TensorFlow's visualization capabilities are also held in higher esteem.

## CHOOSING A DEEP LEARNING FRAMEWORK

According to Mark Twain, "All generalizations are wrong including this one." Many personal and project-related issues can affect which deep learning framework you choose. Still, if you search the internet enough, you can find some general guidelines for the selection of a deep learning framework:

- If you're brand new to deep learning, consider Keras, followed by PyTorch.
- If you're new and part of a research community, consider PyTorch.
- If you're an experienced researcher, you'll probably prefer PyTorch.
- Developers wanting a quick plug-and-play framework will prefer Keras.
- If you're experienced and want an industry job, consider TensorFlow.
- If you're working with large datasets and need speed and performance, choose either PyTorch or TensorFlow.
