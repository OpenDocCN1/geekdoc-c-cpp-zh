# # 5 Model Programs

This chapter introduces model programs. We show how to code model programs that work with the tools, by using attributes from the modeling library along with some coding conventions.

In this chapter we also explain the process of writing a model program: the steps you must go through to understand the implementation and design the model program. Writing a model program does not mean writing the implementation twice. By focusing on the purpose of the model, you can write a model program that is much smaller and simpler than the implementation, but still expresses the features you want to test or analyze.

Here in Part II, we explain modeling, analysis, and testing with finite model programs that can be analyzed exhaustively (completely). The programs and systems we model here are “infinite” – perhaps not mathematically infinite, but too large to analyze exhaustively. One of the themes of this chapter is how to finitize (make finite) the model of an “infinite” system. Starting in Part III, the model programs are also “infinite”; we finitize the analysis instead.

In this chapter we develop and explain three model programs: a newreader user interface, the client/server system of Chapter 2, and the reactive newscast of Chapter 3. We will perform safety and liveness analyses of the reactive system model in Chapter 6. We will generate and check tests of the implementation using the client/server model in Chapter 8.

# ## 5.1 States, actions, and behavior

First we must define some basic concepts and vocabulary. We will demonstrate these concepts in the sections that follow.

A model program is a program that describes the behavior of another program or system called the implementation. We say system here because the implementation need not be a single program. A single model program can represent a concurrent