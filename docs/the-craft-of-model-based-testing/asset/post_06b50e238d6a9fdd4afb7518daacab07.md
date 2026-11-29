
like JUnit or Selenium (http://graphwalker.github.io/features/). The end result is that, in theory, it can serve as a critical component in a system, which will generate and run a complete set of tests on the designed software.

Many open-source tools suffer from relatively weak documentation and complex installations requiring in-depth knowledge about each of the various obscure tools being used. Graphwalker is definitely not an exception. Although a stand-alone jar file is available, instructions on using this are not clear, and Graphwalker requires a significant amount of knowledge to actually use it. The "how to" page used to get started offers a minimal set of instructions. There is only a small support community for Graphwalker (there is not even a Graphwalker tag in StackOverflow).

## 20.5.2 Using Graphwalker

In order to use Graphwalker, the user must have Apache Maven and several additional plugins. This installation requires the would-be user to wander over much of the web, to make several modifications to Windows environmental variables, and to modify the security settings just to run the examples given. These examples are not too helpful either given that they were tests of some websites. Running the stand-alone jar file by itself was not helpful either as it tended to offer either minimal responses or just refer the user to the help file.

Despite the difficulty in setting up the environment, the experience of setting up the other critical tool, yEd, was quite painless. Installation was simple and painless, and the tool was very simple to use. It is a fantastic lightweight tool for designing flowcharts, and it automatically saved them in the compatible GraphML format, so there was no need to do any sort of export. The graph design using yEd turned out to be a rather simple process. Initially, the flowchart version of the Insurance program was recreated in yEd. The tool performed well and was a highly effective means of generating this flowchart. There was relatively little frustration, and the end result was pretty reasonable. Note that it also is very simple to copy the graph directly onto the clipboard and use it in the document. This was a useful exercise, but the actual requirement for input into Graphwalker was a finite state machine, which followed specific naming conventions. Using the techniques learned when building the flowchart, it was quite simple to create the two state machines. They cannot start with a number, contain spaces, or any sort of operations. Failure to do this will cause issues when trying to run Graphwalker on an "improper" model.

The test generation is done using command-line instructions. The basic instruction format contains the following steps:

- `java -jar graphwalker-cli-3.4.0.jar`: This part is just executing graphwalker.
- `offline`: this tells it that we are not testing a running website/program.
- `--model InsuranceModelPetri.graphml`: passing in the graph.
- `"random(edge_coverage(100))"`: Generator function and stop condition. This is arguably the most critical part. The choices for generator functions are somewhat limited; currently, `random()`, `quick_random()`, and `a_star()` were the only options. The stop conditions are `edge_coverage(percentage)`, `vertex_coverage`, `reached_vertex`, `reached_edge`, `time_duration`, and `never`. See: http://graphwalker.github.io/generators_and_stop_conditions/

With the resulting instruction of: `C:\Users\kylep\Documents\Homework>java -jar graphwalker-cli-3.4.0.jar offline --model InsuranceModelPetri.graphml "random(edge_coverage(100))" --start-element s1_Idle`.

Each run of Graphwalker generated a random run through the program that followed a path until all of the edges were reached, or it could not proceed any further. This means that to thoroughly test any given state machine, it is necessary to add an additional edge from the endpoint to the startpoint.

Here is the beginning part of the generated test sequence on the insurance model (the full model output is 123 lines):

```
{"currentElementName":"s1_Idle"}
{"currentElementName":"e4_Idle"}
{"currentElementName":"s2_Age_Multiplier"}
{"currentElementName":"e6_A5"}
{"currentElementName":"s3_Apply_Claims_Penalty"}
{"currentElementName":"e9_A7"}
{"currentElementName":"s4_Good_Student"}
{"currentElementName":"e11_A7"}
{"currentElementName":"s5_Non_Drinker"}
{}
{"currentElementName":"s6_Done"}
```

## 20.5.3 General Comments

Graphwalker is a potentially very powerful tool. It offers a reasonably quick automatic test tool, and it works quite well in the environment for which it was designed, namely a Java program being managed by Apache Maven. In addition, yEd is an excellent tool. It was simple to use and took very little time to create, edit, or export graphs to pretty much anything, and it worked well with the Windows environment. The lack of documentation is problematic, and even more worrying, that there is not currently a very large support community for this, which means that there will be a lot of struggling to get Graphwalker to be operational. Given the difficulty involved in setting up the environment, it would also not necessarily be recommended to try switching to it just for the automated test capabilities provided by Graphwalker.

This section is derived from a report by Grand Valley State University graduate students Kyle Prins and Sekhar Cherukuri.

## 20.6 fMBT

The fMBT (free model-based testing) tool was developed by the Intel Corp. It is suitable for testing anything from individual C++ classes to GUI applications, mobile devices, and distributed systems as well as different platforms. fMBT provides a model editor, test generator, and adapters for testing through various interfaces and tools for analyzing logs [Binder 2012].

### 20.6.1 About fMBT

fMBT is Linux-based software, so configuration of a virtual machine is necessary. Ubuntu is a popular Linux distribution and is the recommended choice for this process. Intel provides very useful command-line snippets for installing all packages necessary for operating fMBT, but the snippets were in separate places and not easy to find: one is located in the main README file and the other on their website. The installation is rather quick, and the software must be launched from the terminal with the command 'fmbt-editor', and the fMBT GUI would launch to allow the user to create new tests. From there, the user can create a new AAL/Python model. AAL (Adapter Action Language) is used to create tests. AAL modeling language defines models using preconditions (guard) and postconditions (body).

### 20.6.2 Using fMBT

The installation compressed folder came with a few examples, all of which contained models importing a class file, but it was found to be impossible as each line of Python was matched with a syntax error within the fMBT editor. To use fMBT, the user must create a model in a Python class file.

If a user places the file adjacent to the running AAL file as with the examples and uses the same file import language used in those models, the user will be greeted by syntax errors for almost every line. After two hours of troubleshooting, the student team concluded that this task is more complicated than anticipated and difficult without formal instruction. The team then decided to enter everything manually; however, the tool's Python syntax is different from common Python compiler syntax. For example, the use of the "+=" operator is perfectly valid in most OOP languages but not within fMBT's editor.

The documentation available for the tool is very sparse, and the only provided tutorial was difficult to relate to the Insurance Problem. The team could also not find a way to allow for varied input, so it had to assign default, valid values to each variable. The Insurance program is quite small, and the team had tried to implement all the logic into one test step (which passed), but there was no output from the program by way of program graphs or any other advertised visualizations. Using fMBT on the Garage Door controller was even more difficult, hence less successful.

### 20.6.3 General Comments

The tool was very difficult to use, especially considering users who lack Python experience. However, with repeated uses with different problems, the team could see the merit in fMBT being used not only because it is open source, but also because it is very fast in developing test cases.

fMBT can be a very powerful tool and great option provided the users are familiar with the OS environments and languages. The tool offers great features for being open source, such as generation of program graphs with variable tracing and bar graphs for tracking the number of steps through the program for each block. The features and ease-of-use of fMBT are lacking compared to commercial model based testing software, but there are better free options by way of IDE plugins for Visual Studio and Eclipse. fMBT is not meant for beginner-level testers, and the documentation needs improvement. The tool is very difficult to use, especially if a user has a lack of Python experience.

This section is derived from a report by Grand Valley State University graduate students Mohamed Azuz and Ron Foreman.

## Reference

[Binder 2012] Binder, Robert V., blog. http://robertvbinder.com/open-source-tools-for-model-based-testing/, April 17, 2012.
