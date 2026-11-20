)
Allow the compiler to process floating-point values in addition to integers. The Simpletron Simulator must also be modified to process floating-point values.

### 21.34 (A Simple Interpreter)

An interpreter is a program that reads a high-level-language program statement, determines the operation to be performed by the statement and executes the operation immediately. The high-level-language program is not converted into machine language first. Interpreters execute more slowly than compilers do, because each statement encountered in the program being interpreted must first be deciphered at execution time. If statements are contained in a loop, they’re re-deciphered each time they are encountered in the loop. Early versions of the BASIC programming language were implemented as interpreters.

Write an interpreter for the Simple language discussed in Exercise 21.30. The program should use the infix-to-postfix converter developed in Exercise 21.12 and the postfix evaluator developed in Exercise 21.13 to evaluate expressions in a Sentinel statement. The same restrictions placed on the Simple language in Exercise 21.30 should be adhered to in this program. Test the interpreter with the Simple programs written in Exercise 21.30. Compare the results of running these programs in the interpreter with the results of compiling the Simple programs and running them in the Simpletron simulator built in Exercise 7.37.

This page intentionally left blank.

## 22 JavaFX Graphics and Multimedia

## Objectives

In this chapter you'll:

- Use JavaFX graphics and multimedia capabilities to make your apps “come alive” with graphics, animations, audio and video.
- Use external Cascading Style Sheets to customize the look of Nodes while maintaining their functionality.
- Customize fonts attributes such as font family, size and style.
- Display two-dimensional shape nodes of types Line, Rectangle, Circle, Ellipse, Arc, Path, Polyline and Polygon.
- Customize the stroke and fill of shapes with solid colors, images and gradients.
- Use Transforms to reposition and reorient nodes.
- Display and control video playback with Media, MediaPlayer and MediaView.
- Animate Node properties with Transition and Timeline animations.
- Use an AnimationTimer to create frame-by-frame animations.
- Draw graphics on a Canvas node.
- Display 3D shapes.

![](img/4280821619cd5e3c795c4b5e26f298e0_952_0.png)

| 22.1 Introduction | 22.5 Transforms |
| :--- | :--- |
| 22.2 Controlling Fonts with Cascading Style Sheets (CSS) | 22.6 Playing Video with Media, MediaPlayer and MediaViewer |
| 22.2.1 CSS Styles That Style the GUI | 22.6.1 VideoPlayer GUI |
| 22.2.2 FXML That Defines the GUI—Introduction to XML Markup | 22.6.2 VideoPlayerController Class |
| 22.2.3 Referencing the CSS File from FXML | 22.7 Transition Animations |
| 22.2.4 Specifying the VBox's Style Class | 22.7.1 TransitionAnimations.fxml |
| 22.2.5 Programmatically Loading CSS | 22.7.2 TransitionAnimationsController Class |
| 22.3 Displaying Two-Dimensional Shapes | 22.8 Timeline Animations |
| 22.3.1 Defining Two-Dimensional Shapes with FXML | 22.9 Frame-by-Frame Animation with AnimationTimer |
| 22.3.2 CSS That Styles the Two-Dimensional Shapes | 22.10 Drawing on a Canvas |
| 22.4 Polylines, Polygons and Paths | 22.11 Three-Dimensional Shapes |
| 22.4.1 GUI and CSS | 22.12 Wrap-Up |
| 22.4.2 PolyShapesController Class | |
| Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises |

### 22.1 Introduction

In this chapter, we continue our discussion of JavaFX from Chapters 12 and 13. Here, we present various JavaFX graphics and multimedia capabilities. You’ll:

- Use external Cascading Style Sheets (CSS) to customize the appearance of JavaFX nodes.
- Customize fonts and font attributes used to display text.
- Display two-dimensional shapes, including lines, rectangles, circles, ellipses, arcs, polylines, polygons and custom paths.
- Apply transforms to nodes, such as rotating a Node around a particular point, scaling, translating (moving) and more.
- Display video and control its playback (e.g., play, pause, stop, and skip to specific time).
- Animate JavaFX Nodes with Transition and Timeline animations that change Node property values over time. As you’ll see, the built-in Transition animations change specific JavaFX Node properties (such as a Node’s stroke and fill colors), but Timeline animations can be used to change any modifiable Node property.
- Create frame-by-frame animations with an AnimationTimer.
- Draw two-dimensional graphics on a Canvas Node.
- Display three-dimensional shapes, including boxes, cylinders and spheres.

Throughout this chapter, we do not show each example’s Application subclass, because it performs the same tasks we demonstrated in Chapters 12 and 13. Also, some examples do not have controller classes because they simply display JavaFX controls or graphics to demonstrate CSS capabilities.

### Project Exercises

At the end of this chapter, we provide dozens of project exercises that you’ll find challenging and hopefully entertaining. These will reinforce techniques you’ve learned and encourage you to investigate additional JavaFX graphics and multimedia capabilities in Oracle’s online JavaFX documentation. The Block Breaker, SpotOn, Horse Race, Cannon and other exercises will give you experience with game-programming fundamentals.

### 22.2 Controlling Fonts with Cascading Style Sheets (CSS)

In Chapters 12–13, you built JavaFX GUIs using Scene Builder. You specified a particular JavaFX object’s appearance by selecting the object in Scene Builder, then setting its property values in the Properties inspector. With this approach, if you want to change the GUI’s appearance, you must edit each object. If you have a large GUI in which you want to make the same changes to multiple objects, this can be time consuming and error prone.

In this chapter, we format JavaFX objects using a technology called Cascading Style Sheets (CSS) that’s typically used to style the elements in web pages. CSS allows you to specify *presentation* (e.g., fonts, spacing, sizes, colors, positioning) separately from the GUI’s *structure* and *content* (layout containers, shapes, text, GUI components, etc.). If a JavaFX GUI’s presentation is determined entirely by CSS rules, you can simply swap in a new style sheet to change the GUI’s appearance.

In this section, you’ll use CSS to specify the font properties of several Labels and the spacing and padding properties for the VBox layout that contains the Labels. You’ll place CSS rules that specify the font properties, spacing and padding in a separate file that ends with the .css filename extension, then reference that file from the FXML. As you’ll see,

- before referencing the CSS file from the FXML, Scene Builder displays the GUI without styling, and
- after referencing the CSS file from the FXML, Scene Builder renders the GUI with the CSS rules applied to the appropriate objects.

For a complete reference that shows

- all the JavaFX CSS properties,
- the JavaFX Node types to which the attributes can be applied, and
- the allowed values for each attribute

visit:

```
https://docs.oracle.com/javase/8/javafx/api/javafx/scene/doc-files/cssref.html
```

### 22.2.1 CSS That Styles the GUI

Figure 22.1 presents this app’s CSS rules that specify the VBox’s and each Label’s style. This file is located in the same folder as the rest of the example’s files.

### .vbox CSS Rule—Style Class Selectors

Lines 4–7 define the .vbox CSS rule that will be applied to this app’s VBox object (lines 8–18 of Fig. 22.2). Each CSS rule begins with a CSS selector which specifies the JavaFX objects that will be styled according to the rule. In the .vbox CSS rule, .vbox is a style

```
/* Fig. 22.1: FontsCSS.css */
/* CSS rules that style the VBox and Labels */

.vbox {
   -fx-spacing: 10;
   -fx-padding: 10;
}

#label1 {
   -fx-font: bold 14pt Arial;
}

#label2 {
   -fx-font: 16pt "Times New Roman";
}

#label3 {
   -fx-font: bold italic 16pt "Courier New";
}

#label4 {
   -fx-font-size: 14pt;
   -fx-underline: true;
}

#label5 {
   -fx-font-size: 14pt;
}

#label5 .text {
   -fx-strikethrough: true;
}
```

**Fig. 22.1 | CSS rules style the VBox and Labels.**

class selector. The CSS properties in this rule are applied to any JavaFX object that has a styleClass property with the value “vbox”. In CSS, a style class selector begins with a dot (.) and is followed by its class name (not to be confused with a Java class). By convention, selector names typically have all lowercase letters, and multi-word names separate each word from the next with a dash (–).

Each CSS rule’s body is delimited by a set of required braces ({}) containing the CSS properties that are applied to objects matching the CSS selector. Each JavaFX CSS property name begins with -fx- followed by the name of the corresponding JavaFX object’s property in all lowercase letters. So, -fx-spacing in line 5 of Fig. 22.1 defines the value for a JavaFX object’s spacing property, and -fx-padding in line 6 defines the value for a JavaFX object’s padding property. The value of each property is specified to the right of the required colon (:). In this case, we set -fx-spacing to 10 to place 10 pixels of vertical

1. According to the JavaFX CSS Reference Guide at https://docs.oracle.com/javafx/8/javafx/api/javafx/scene/doc-files/cssref.html, JavaFX CSS property names are designed to be processed in style sheets that may also contain HTML CSS. For this reason, JavaFX’s CSS property names are prefixed with “-fx-” to ensure that they have distinct names from their HTML CSS counterparts.
