

```
[ [ ooooooo ]
[   oooooo ]
[     oo   ]
[          ]
[          ] ] -> 270 deg
```

```
[ [        ]
[   o      ]
[   ooo    ]
[   ooo    ]
[   ooo    ]
[   oooooo ]
[   oooooo ]
[          ] ] -> 315 deg
```

Once the training is complete, the patterns are presented.

## Where to Go from Here

After reading this book, you should have a good idea of how to make use of Encog. This book was kept very general, as it attempted to cover a broad range of topics applicable to Encog. We are also creating more specialized material for Encog. These can be found at the following URL.

http://www.heatonresearch.com/

We hope to produce several focused e-books on specific areas of Encog programming, such as more advanced market prediction and pattern recognition.

Encog is an open source project that has received contributions from several programmers. If you are interested in contributing code to the Encog project, please contact us at the above URL.

## Summary

Most of this book has been about feedforward, recurrent, and self-organizing map neural networks. In this chapter you learned about some of the other network types supported by Encog. Though these network types are used much less frequently than the other types in this book, they do have their uses. In this chapter we saw the Radial Basis Function network, the Adaptive Resonance Theory network and the Counter-Propagation network.

The Radial Basis Function (RBF) network is a network with a hidden layer based on radial basis functions. Radial basis functions can be used to approximate other complex functions. This gives the RBF hidden layer a much more advanced activation function than traditional, feedforward neural networks.

The Adaptive Resonance Theory (ART) network learns to group patterns as they are presented to it. This network trains as it accepts patterns to classify. The output neurons represent the groups that the input neurons are classified into.

The Counter-Propagation Network (CPN) is a hybrid network that makes use of both supervised and unsupervised training. This network contains instar and outstar layers. The instar layer is trained in an unsupervised way; the outstar uses supervised training.

This concludes this book on Encog programming. Encog is an ever-evolving project. For more information on current Encog projects and additional articles about Encog, visit the following URL:

http://www.encog.org/

Encog is very much shaped by input from its users. We would love to hear about how you are using Encog and what new features may be beneficial as well. No software product, or book, is perfect. Bug reports are also very helpful as well. There is a forum at the above URL that can be used for the discussion of this book and Encog.

## Terms

- Adaptive Resonance Theory
- Counter-Propagation Neural Network
- Instar Training
- Outstar Training
- Plasticity
- Radial Basis Function
- Radial Basis Function Network

## Questions for Review

- 1. How is an ART network similar to a SOM network? How do they differ?
- 2. Describe what happens during instar training.
- 3. What must be true of the input provided to an ART1 network?
- 4. Describe what happens during outstar training.
- 5. When is the ART network actually trained?
- 6. How does an ART network exhibit plasticity?
- 7. How is a RBF network different than traditional feedforward neural networks?
- 8. How do you train a RBF network in Encog?
- 9. What determines the number of groups an ART network can recognize?
- 10. Is Encog open source? Can anyone contribute to Encog?

## Appendix A: Installing and Using Encog

- Downloading Encog
- Running Examples
- Running the Workbench

This chapter shows how to install and use Encog. This consists of downloading Encog from the Encog Web site, installing and then running the examples. You will also be shown how to run the Encog Workbench. Encog makes use of .Net. This chapter assumes that you have already downloaded and installed the .Net runtime, as well as Visual Studio, or some other C# IDE.

Encog currently requires .Net Runtime 3.5 or higher. It is assumed that you are using Visual Studio 2008 or higher. Though Encog will likely work with other C# IDEs, such as SharpDevelop, this guide assumes you are using Visual Studio 2008. You can download a free copy of Visual Studio, if you meet certain requirements, from the following URL.

http://www.microsoft.com/express

We will begin with installing Encog.

### Installing Encog

You can always download the latest version of Encog from the following URL:

http://www.encog.org

On this page, you will find a link to download the latest version of Encog and find the following files at the Encog download site:

- The Encog Core
- The Encog Examples
- The Encog Workbench
- The Encog Workbench Source Code

For this book, you will need to download the first three files (Encog Core, and Encog Examples and Encog Workbench). Make sure you select the .Net/C# version of Encog, as there is also a Java version of Encog.

There will be several versions of the workbench available. You can download the workbench as a Windows executable, a universal script file, or a Macintosh application. Choose the flavor of the workbench that is most suited to your computer. You do not need the workbench source code to use this book.

### Compiling the Encog Core

Unless you would like to modify Encog itself, it is unlikely that you would need to compile the Encog core. Compiling the Encog core will recompile and rebuild the Encog core DLL file. It is very easy to recompile the Encog core using Visual Studio. Look inside of the Encog core archive and you will find a Microsoft Solution (.sln) file named encog-core-cs.sln. Open this file and you will see Encog in Visual Studio, as seen in Figure A.1.

### Figure A.1: Encog Core in Visual Studio

![](img/ca527e33755705ea7936d7eb25387bb5_445_0.png)

To recompile the Encog DLL, simply choose “Build” and then “Rebuild Solution”, as you would rebuild any project. Once the project has been rebuilt, you will find the new Encog core DLL file in the bin\release directory of your project.

### Compiling and Executing Encog Examples

The Encog examples are packaged as one Microsoft Solution (.sln) file with one Microsoft Visual Studio Project (.csproj) file for each of the examples. You can execute these individual projects to run each example.

Most of the Encog examples are “console mode”. This allows you to see how to create neural networks without a great deal of “GUI overhead”. To run a console example you must execute the ConsoleExamples provided in the examples project. If you execute it with no arguments, you will see the following output.

```
Must specify the example to run as the first argument
The following commands are available:
adalinedigits
tsp-anneal
arti-classify
bam
benchmark
tsp-boltzmann
cpn
xor-elman
tsp-genetic
hopfield-simple
hopfield-associate
xor-jordan
market
multibench
xor-anneal
xor-backprop
xor-gaussian
xor-genetic
xor-manhattan
xor-radial
xor-rprop
xor-scg
xor-thresholdless
forest
lunar
image
persist-encog
persist-serial
sunspots
```

This gives you the commands you can use to run the individual examples. For example, to run the RPROP example, use the following command.

```
ConsoleExamples -pause xor-rprop
```

You can also tell the example to pause the output. This can be very useful when you execute from Visual Studio. Otherwise you will not see the example, because the window closes too fast.

```
ConsoleExamples -pause xor-rprop
```

Appendix B shows the locations of each of these examples.

### Third-Party Libraries Used by Encog

There are only two external DLL files needed for the examples to run. They are contained in a directory named dll. These DLLs are summarized here.

- encog-core.cs.dll
- log4net.dll
- nunit.core.dll
- nunit.core.interfaces.dll
- nunit.uikit.dll

The first DLL is the Encog core. All projects that make use of Encog will use the Encog core. The second DLL is log4net. LOG4NET is a logging package used by many applications. LOG4NET is based on a similar package, named LOG4J that is used by Encog Java. The last three DLLs are used by NUNIT, which provides unit testing for Encog.

### Running an Example from the Command Line

Any of the Encog examples can be run from the command line. Simply navigate to the directory that contains the example's EXE file. Once inside of that directory execute the example as you would any application by typing its name and pressing the enter key.

