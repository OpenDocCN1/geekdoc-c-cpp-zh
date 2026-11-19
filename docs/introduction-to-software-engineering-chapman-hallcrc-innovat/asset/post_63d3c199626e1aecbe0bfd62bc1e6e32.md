
## Structural patterns

- 6. Adapter
- 7. Bridge
- 8. Composite
- 9. Decorator
- 10. Façade
- 11. Flyweight
- 12. Proxy

## Behavioral patterns

- 13. Chain of responsibility
- 14. Command
- 15. Interpreter
- 16. Iterator
- 17. Mediator
- 18. Memento
- 19. Observer
- 20. State
- 21. Strategy
- 22. Template method
- 23. Visitor

Clearly, the determination of available classes in class libraries is only a starting point when designing object-oriented programs. However, it is an essential step in designing an object-oriented system.

## 4.11 USER INTERFACES

The marketplace success of many software products depends much more on the software’s user interface or the set of visible features than on hidden features such as robustness. This is especially true in crowded markets such as applications software for personal computers in which there are many competing products.

In this section, we will present a brief overview of this essential topic. The intention is to convince you that there is more to user interface design than the use of multiple colors, flashing messages, clever icons, sound, or computer animation. There is both an art and a science to user interface design.

Most current software systems have user interfaces based on the window, interaction, mouse, pointer (WIMP) paradigm. The Macintosh operating system and the Microsoft Windows variants follow this paradigm, as does software written to use the X Windows and similar utilities for Linux and other UNIX-like environments. The books by Jakob Nielsen (1994) and Ben Shneiderman (1980) provide excellent overviews of human-computer interaction and their roles in good software design. Their discussion applies even today to most user interfaces of software systems that run on desktop or laptop computers with substantial screen real estate.

The WIMP paradigm has been extended by the user interfaces of tablets such as the iPad and smartphones such as the iPhone and Android, with their capacitive multitouch screens allowing one or more fingers to be used for both the selector and pointer actions of traditional mice. Jakob Nielsen and Raluca Budiu have written a book on usability of software on mobile devices (Nielsen and Budiu, 2012). A discussion of the problems in developing user interfaces for tablets and smartphones with their limited screen real estate is beyond the scope of this book.

The graphical user interfaces of high-quality software packages and web pages all have a consistency that is reflected in the simplicity of their menu design. For example, most graphical user interfaces for personal computer software have pull-down menus with file operations at the top of the screen on the left-hand side.

We will now distinguish between a pull-down and a pop-up menu. A pull-down menu is one in which the user selects an option from a set of options by moving a pointing device such as a mouse to a fixed position and selecting that position by pressing a mouse button or some other selection device. This sequence of operations makes a menu appear below the place where the pointing device was placed. The user then moves the pointing device down the list of menu options until he or she selects one of the options. (The user has the option of terminating this process by releasing the mouse button or moving the mouse to another position.) The initial set of options listed in a pull-down menu is always available to the user.

In contrast to the information in a pull-down menu, none of the information in a pop-up menu is visible to a user unless the user takes a specific action, such as pressing a mouse button or the equivalent combination of keystrokes.

The action of a typical pull-down menu before and after a mouse button is pressed is illustrated in Figures 4.12 and 4.13. Compare these menus to Figures 4.14 and 4.15, which illustrate the action of pop-up menus. Note that the pull-down menus appear at the top of the screen illustrated in Figure 4.12 as long as this application (Microsoft Word) is running and the window is displayed on the screen. Contrast this to the situation in Figure 4.13 in which the same pull-down menu is shown together with a new menu that is obtained by the selection of an option from this menu.

The wide range of options caused by the availability of pull-down and pop-up menus causes great problems for an interface designer. He or she has to be careful to not use these tempting features just because they are available. The following guidelines are helpful:

- Use a pull-down menu when the options should always be visible.
- Use a pull-down menu to supply a set of options for a novice user.
- Use a pop-up menu when the options need not always be visible.
- Use a pop-up menu to provide shortcuts for an experienced user.

![](img/6aa418b527f154149be108dbc7a8d173_220_0.png)

FIGURE 4.12 An example of a pull-down menu before a selection is made.

![](img/6aa418b527f154149be108dbc7a8d173_220_1.png)

FIGURE 4.13 An example of a pull-down menu after a selection is made.

![](img/6aa418b527f154149be108dbc7a8d173_221_0.png)

FIGURE 4.14 An example of a pop-up menu before an initial selection.

![](img/6aa418b527f154149be108dbc7a8d173_221_1.png)

FIGURE 4.15 An example of a pop-up menu after a selection is made.

The guidelines are necessarily incomplete because of space limitations and because of the wide range of applications and potential users. Nonetheless, they illustrate some of the major problems for an interface designer: needing a consistent approach to the interface's design, while simultaneously providing the necessary help for a novice user and powerful time-saving shortcuts to make an experienced user more productive.

We note that in many situations, a graphical user interface is not appropriate. Consider the case of my colleague at Howard University, Peter Keiller, who collaborates with colleagues in software reliability research all over the world. He and his research assistant, Claude Charles, have developed a set of tools to analyze data files to assess the rate of growth in the reliability of software systems. The data files contains the times that software faults occurred during the testing process.

Because many of the systems Keiller considers are not connected to the Internet for security reasons, he often has to do this research without access to workstations and servers available at his home environment at Howard University. He thus developed a smaller version for his software tool set for a personal computer. The tool set must work in all environments and, thus, graphical user interfaces could not be used.

In Figure 4.16, we present another example of a menu-driven, nongraphical user interface for a system used to select a series of files to be analyzed by a software system. It was developed on a system with character-based terminals and considerable effort went into the development of text files that were printed to simulate graphical terminal screens. An example of such a menu for a system named SANAC used to measure coupling with programs is shown in Figure 4.16.

Menu items can be grouped in several ways. The most common organizations are by functionality or alphabetically. It is generally preferable to order different options by the ones most likely to be used. It is generally agreed that the exit option should be the last one available in each menu in which it appears.

Of course the worst possible mistake in user interface design is to expect the user to provide input without a prompt and a description of the input. What do you do in response to a user interface prompt such as that shown in Figure 4.17?

| S | A | N | A | C | Main menu |
|---|---|---|---|---|---|
| 1. Coupling measures | | | | | |
| 2. Coupling description | | | | | |
| 3. Help | | | | | |
| 4. Exit | | | | | |

FIGURE 4.16 An example of a main menu from a text-based, menu-driven system.

```
c:\
```

FIGURE 4.17 The worst possible user interface?
