![](bbox=[0.18, 0.08, 0.82, 0.3])

![](bbox=[0.18, 0.32, 0.82, 0.54])

**FIGURE 28.6** Zooming in and out of a diagram representing an ordinary differential equation: (a) zooming in increases the diagram size and (b) zooming out decreases the diagram size.

be added to the CDiagramEngDoc class with the following prototype: void CDiagramEngDoc::ResetDefaultGeometry(void). Edit the function as shown to determine the scale factor given the default value (50.0) and current value of “m_dDeltaLength” and call ScaleSystemModel() to reset all diagram entity components.

```
void CDiagramEngDoc::ResetDefaultGeometry()
{
    double scale_factor;

    // Divide the original Constructor initialized value by the current
    // value of m_dDeltaLength
    if (m_dDeltaLength != 0)
    {
        scale_factor = 50.0/m_dDeltaLength; // 50.0 is the default value
                                            // of m_dDeltaLength
    }
    else
    {
        scale_factor = 1.0;

```