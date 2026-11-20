hides the FXML details from you, so you can focus on defining what the GUI should contain without specifying how to generate it—this is an example of declarative programming.

> Software Engineering Observation 12.1
> The FXML code is separate from the program logic that's defined in Java source code—this separation of the interface (the GUI) from the implementation (the Java code) makes it easier to debug, modify and maintain JavaFX GUI apps.

# 12.3 JavaFX App Window Structure

A JavaFX app window consists of several parts (Fig. 12.1).

![](bbox=[0.14, 0.31, 0.85, 0.52])

Fig. 12.1 | JavaFX app window parts.

# Controls

Controls are GUI components, such as Labels that display text, TextFields that enable a program to receive user input, Buttons that users click to initiate actions, and more.

# Stage

The window in which a JavaFX app's GUI is displayed is known as the stage and is an instance of class Stage (package javafx.stage).

# Scene

The stage contains one active scene that defines the GUI as a scene graph—a tree data structure of an app's visual elements, such as GUI controls, shapes, images, video, text and more (trees are discussed in Section 21.7). The scene is an instance of class Scene (package javafx.scene).

# Nodes

Each visual element in the scene graph is a node—an instance of a subclass of Node (package javafx.scene), which defines common attributes and behaviors for all nodes. With the exception of the first node in the scene graph—the root node—each node in the scene graph has one parent. Nodes can have transforms (e.g., moving, rotating, scaling), opacity (whether a node is transparent, partially transparent or opaque) and effects (e.g., drop shadows, blurs, reflection and lighting) and more that we'll introduce in Chapter 22.