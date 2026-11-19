```
private:
    QImage& m_Image;
    Image m_Saved;
    double m_RedAdj, m_GreenAdj, m_BlueAdj;
    void adjust(double radj, double gadj, double badj);
};

class MirrorPixels : public QUndoCommand {
public:
    virtual void undo();
    virtual void redo();

    [ ... ]
```

Each of the two operations makes a copy of the original image before changing any of its pixels. Example 10.12 shows the implementation of one of the operation classes, AdjustColors. Its constructor iterates through the pixels of the QImage and calls the pixel() function on each one. pixel() returns the color as an ARGB quad, an unsigned, 8-byte int in the format AARRGGBB, where each pair of bytes represents a component of the color. We operate on this quad (which has been given the typedef QRgb) using the functions qRed(), qGreen(), and qBlue() to tease out the individual values, each between 0 and 255, for the three basic colors.6 It then replaces the pixel with adjusted values for red, green, and blue. Keep in mind that the color adjustment operation multiplies int values by double values and then assigns the products to int variables, which results in truncation. In other words, the adjustment cannot be reversed by performing the inverse multiplication.

The undo() method reverts to the saved copy of the image. The redo() method calls the pixel-changing function.

# EXAMPLE 10.12 src/undo-demo/image-manip.cpp

```
void AdjustColors::adjust(double radj, double gadj, double badj) {
    int h = m_Image.height(), w = m_Image.width());

    int r, g, b;
    QRgb oldpix, newpix;

    m_Saved = m_Image.copy(); // save a copy of entire image

    for(int y = 0; y < h; ++y) {
        for(int x = 0; x < w; ++x) {
```

* The fourth pair holds the value for the alpha component, which expresses the transparency of the pixel. It has a default value of ff (255), i.e., opaque.