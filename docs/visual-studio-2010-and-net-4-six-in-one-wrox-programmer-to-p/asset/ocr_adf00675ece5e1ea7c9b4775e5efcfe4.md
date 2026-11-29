# Moving Annotations

By default, annotations are fixed to the chart area. Because they use a relative coordinate system, you can resize the chart and the annotations also resize, keeping their relative positions.

With a few properties, you can allow the user to select, resize, and move annotations with the mouse. This is a great feature, because you can create applications that allow adding and placing of annotations in your chart at run-time.

Figure 14-48 shows how a RectangleAnnotation in Figure 14-47 has been selected, resized, and moved.

![](bbox=[0.66, 0.105, 0.93, 0.29])

FIGURE 14-48: Annotations can be selected, resized and moved

In Figure 14-48, you can see that the anchor point can be separately moved from the annotation. Once the user has finished moving the annotation, you can write code to query the anchor properties in Table 14-9, and you can save the design.

Table 14-11 describes the properties influencing how the user can interact with annotations at run-time.

# TABLE 14-11: Anchor Properties

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| AllowAnchorMoving | Specifies whether the end user is allowed to move the annotation anchor using a mouse. |
| AllowMoving | Specifies whether the end user is allowed to move an annotation using a mouse. |
| AllowPathEditing | Specifies whether the end user is allowed to move the points of a polygon annotation using a mouse. |
| AllowResizing | Specifies whether the end user is allowed to resize an annotation using a mouse. |
| AllowSelecting | Specifies whether the end user is allowed to select an annotation using a mouse. |
| AllowTextEditing | Specifies whether the text in an annotation may be edited when the end user double-clicks the text. |

If you plan to resize the annotation or edit polyline paths, you must also set AllowSelecting to true.