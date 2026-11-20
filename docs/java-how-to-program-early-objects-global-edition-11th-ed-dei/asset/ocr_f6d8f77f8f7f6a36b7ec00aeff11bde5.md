specifies the font size 14pt—all other aspects of this Label's font are inherited from the Label's parent container. The CSS property

```
-fx-underline: true;
```

indicates that the text in the Label should be underlined—the default value for this property is false.

# #label15 CSS Rule

Lines 26-28 define the #label15 CSS rule that will be applied to the Label with the fx:id label15. The CSS property

```
-fx-font-size: 14pt;
```

specifies the font size 14pt.

# #label15 .text CSS Rule

Lines 30-32 define the #label15 .text CSS rule that will be applied to the Text object within the Label that has the fx:id value "label15". The selector in this case is a combination of an ID selector and a style class selector. Each Label contains a Text object with the CSS class .text. When applying this CSS rule, JavaFX first locates the object with the ID label15, then within that object looking for a nested object that specifies the class text.

The CSS property

```
-fx-strikethrough: true;
```

indicates that the text in the Label should be displayed with a line through it—the default value for this property is false.

# 22.2.2 FXML That Defines the GUI—Introduction to XAML Markup?

Figure 22.2 shows the contents of FontCSS.fxml—the FontCSS app's FXML GUI, which consists of a VBox layout element (lines 8–18) containing five Label elements (lines 12–16). When you first drag five Labels onto the VBox and configure their text (Fig. 22.2(a)), all the Label's initially have the same appearance in Scene Builder. Also, initially there's no spacing between and around the Labels in the VBox.

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- Fig. 22.2: FontCSS.fxml -->
<!-- FontCSS GUI that is styled via external CSS -->
<?import javafx.scene.control.Label?>
<?import javafx.scene.layout.VBox?>
```

Fig. 22.2 | FontCSS GUI that is styled via external CSS. (Part 1 of 2).

+   2. In many of this chapter's examples, after creating a GUI in Scene Builder, we used a text editor to format the FXML, remove unnecessary properties that were inserted by Scene Builder and properties that we specified via CSS rules. For this reason, when you build these examples from scratch, your FXML may differ from what's shown in this chapter. You also can set a property to its default value in Scene Builder to remove it from the FXML.