| PROPERTY | DESCRIPTION |
| :--- | :--- |
| IntervalOffset | Gets or sets the interval offset of an axis. This value is used as the interval offset of the labels of an axis, as well as the major tick marks and grid lines associated with the axis. |
| IntervalOffsetType | This property determines the interval offset type of an axis, and is used for the interval offset type of the labels, major tick marks, or major grid lines of an axis. |
| IntervalType | This property determines the interval type of an axis, and is used for the interval type of the labels, major tick marks, or major grid lines of an axis. |
| CustomLabels | Gets a CustomLabelsCollection object used to store CustomLabel objects. |
| IsLabelAutoFit | Gets or sets a flag that determines whether axis labels are automatically fitted. |
| LabelAutoFitMinFontSize | Gets or sets the minimum font size that can be used by the label auto-fitting algorithm. |
| LabelAutoFitMaxFontSize | Gets or sets the maximum font size that can be used by the label auto-fitting algorithm. |
| LabelAutoFitStyle | Gets or sets the allowable label changes that can be made to enable the label to be fit along an axis. |
| LabelStyle | Specifies the style, formatting, and so forth, of axis labels. |
| | If the IsLabelAutoFit property is true, the font size, font angle, and the use of offset labels are determined automatically. If you set any one of the LabelStyle.Font.Size, Angle, or IsStaggered properties, the LabelAutoFit property will be set to false. |
| MaximumAutoSize | Gets or sets the maximum size of the axis, measured as a percentage of the chart area. This value is used by the automatic layout algorithm. |
| Enabled | Gets or sets a value that indicates whether an axis is enabled. If an axis is not enabled, the axis, along with its attributes (tick marks, strip lines, labels, and so forth), will not be displayed. If an axis is enabled, the axis, along with all its attributes (tick marks, strip lines, labels, and so forth), will be displayed, regardless of whether or not it is being used to plot a Series. If a value of Auto is used, an axis may or may not be displayed, depending on whether it is being used to plot a Series. The axes that are used to plot data are determined by the XAxisType and YAxisType property settings. |