![](bbox=[0.333, 0.086, 0.663, 0.347])

FIGURE 30.2 AnnotationDialog dialog window used to set up the annotation, showing the default variable settings.

to the CAnnotation class and edit it as shown. The idea concerning the introduction of the private CFont variable and CreateAnnotationFont() method follows the work of Chapman [1].

```
void CAnnotation::CreateAnnotationFont(CFont &fAnnotationFont) const
{
    int iHeight = 0;        // height of display area
    int iItalic = 0;        // italic font: (0) regular, (1) italic
    int iWeight = FW_REGULAR; // weight correos. to style

    // Check if a font has been selected
    if(m_strFont != "")
    {
        // Size
        iHeight = m_iSize;

        // Style
        if(m_strStyle == "Regular")
        {
            iItalic = 0;
            iWeight = FW_REGULAR;
        }
        else if(m_strStyle == "Italic")
        {
            iItalic = 1;
            iWeight = FW_REGULAR;
        }
        else if(m_strStyle == "Bold")
        {
            iItalic = 0;
            iWeight = FW_BOLD;
        }
        else if(m_strStyle == "Bold Italic")
```