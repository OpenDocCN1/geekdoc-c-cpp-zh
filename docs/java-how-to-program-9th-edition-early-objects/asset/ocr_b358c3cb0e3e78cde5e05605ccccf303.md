| 25.1 Introduction | 25.7 JDesktopPane and JInternalFrame |
| 25.2 JSlider | 25.8 JTabbedPane |
| 25.3 Windows: Additional Notes | 25.9 Layout Managers: BoxLayout and GridBagLayout |
| 25.4 Using Menus with Frames | 25.10 Wrap-Up |
| 25.5 JPopupMenu | |
| 25.6 Pluggable Look-and-Feel | |
| Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises |

# ## 25.1 Introduction

In this chapter, we continue our study of GUIs. We discuss additional components and layout managers and lay the groundwork for building more complex GUIs.

We begin our discussion with sliders that enable you to select from a range of integer values. Next, we discuss some additional details of windows. You’ll learn to use menus that enable the user to effectively perform tasks in the program. The look-and-feel of a Swing GUI can be uniform across all platforms on which a Java program executes, or the GUI can be customized by using Swing’s pluggable look-and-feel (PLAF). We provide an example that illustrates how to change between Swing’s default metal look-and-feel (which looks and behaves the same across platforms), the Nimbus look-and-feel (introduced in Chapter 14), a look-and-feel that simulates Motif (a popular UNIX look-and-feel) and one that simulates Microsoft’s Windows look-and-feel.

Many of today’s applications use a multiple-document interface (MDI)—a main window (often called the parent window) containing other windows (often called child windows) to manage several open documents in parallel. For example, many e-mail programs allow you to have several e-mail windows open at the same time so that you can compose or read multiple e-mail messages. We demonstrate Swing’s classes for creating multiple-document interfaces. The chapter finishes with a series of examples discussing additional layout managers for organizing graphical user interfaces.

Swing is a large and complex topic. There are many more GUI components and capabilities than can be presented here. Some more Swing GUI components are introduced in the remaining chapters of this book as they’re needed.

# ## 25.2 JSlider

JSliders enable a user to select from a range of integer values. Class JSlider inherits from JComponent. Figure 25.1 shows a horizontal JSlider with tick marks and the thumb that allows a user to select a value. JSliders can be customized to display major tick marks, minor tick marks and labels for the tick marks. They also support snap-to-ticks, which cause the thumb, when positioned between two tick marks, to snap to the closest one.

![](bbox=[0.28, 0.87, 0.62, 0.91])

Fig. 25.1 | JSlider component with horizontal orientation.