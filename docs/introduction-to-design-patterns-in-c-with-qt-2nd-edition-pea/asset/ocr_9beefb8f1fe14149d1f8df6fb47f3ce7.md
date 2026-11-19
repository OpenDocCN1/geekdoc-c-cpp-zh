```
void UndoMainWin::on_adjustColorButton_clicked() {
    double radj (ui->redSpin->value()), gadj (ui->greenSpin->value()),
           badj (ui->blueSpin->value());
    AdjustColors *ac = new AdjustColors(m_image, radj, gadj, badj);
    m_Stack.push(ac);
    displayImage(m_image);
}
[ . . . . ]
```

> Neither a QObject nor a child, it must be deleted explicitly.

# 10.5.1.1 Exercises: QUndoCommand and Image Manipulation

Add some other undoable image manipulation operations to Example 10.11. Here are some ideas to try:

+   1. Monochrome—Convert a three-color image to a monochrome image with a grayscale. Gray is produced by setting all three color components to the same value. Unfortunately, if you simply replace each color value by the average of the three for all pixels in the image, the overall effect is to make the image seem too dark. The standard approach to producing an acceptable grayscale image is to correct for the fact that blue is considered to be a “darker” color than red. You can adjust each pixel by applying commonly used weight factors to each of the three colors’ redVal *= 0.30, greenVal *= 0.59, blueVal *=0.11; Then you can compute the luminance of that pixel. Luminance (or intensity) is an int equal to the weighted average of the three color values. In this case, because you have already weighted them, luminance = redVal + greenVal + blueVal Finally, replace each of the three color values of the pixel with the luminance.

+   2. Negative—Convert a three-color image to its negative. To do this, simply replace each color value v by 255 – v.

+   3. Scramble colors—For each pixel, permute the color values so that the red value gets the original blue value, the green value gets the original red value, and the blue value gets the original green value.

7 For example, http://tinyurl.com/ydpjyk discusses luminance.