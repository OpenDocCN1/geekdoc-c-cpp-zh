Table 14-3 summarizes the properties you can use to customize the three-dimensional view.

# TABLE 14-3: ChartArea3DStyle Properties

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| Enable3D | Gets or sets a flag that toggles the three-dimensional rendering on and off for a chart area. |
| Inclination | Gets or sets the angle of rotation around the horizontal axes for three-dimensional chart areas. |
| IsClustered | Gets or sets a flag that determines whether the data series for a bar or column chart are clustered (that is, displayed along distinct rows). For example, in Figure 14-40, you can see three series. Two of them use a column chart, the third one uses a spline area chart. The IsClustered flag is set to true, and so the two column charts share the same cluster. Should you set this flag to false, you would see the chart as shown in Figure 14-41. |
| IsRightAngleAxes | Gets or sets a flag that determines whether a chart area is displayed using an isometric projection. Isometric views are not actually three-dimensional, because the displayed angles of rotation may not match the actual angles of rotation around the vertical and horizontal axes. The actual angles are controlled using the Rotation and Inclination properties, respectively. |
| LightStyle | Gets or sets the style of lighting for a three-dimensional chart area. Use the LightStyle.None value when you want no lighting to be applied. LightStyle.Simplistic provides you with a simple lightening where the hue of all chart area elements is fixed. When LightStyle.Realistic is applied, the hue of all chart area elements changes, depending on the amount of rotation. |
| Perspective | Gets or sets the percent of perspective for a three-dimensional chart area. The allowable range is 0 to 100 percent, and the default is 0 percent. If you set the Perspective property, the IsRightAngleAxes property will be automatically set to false, because these properties are mutually exclusive. |
| PointDepth | Gets or sets the depth of data points displayed in a three-dimensional chart area. The PointDepth property can be applied to the depth of bar, column, line, pie, and spline chart data points only. If you set this property for other chart types (for example, bubble and point charts) that cannot have their point depths "stretched," it will reserve extra space for the data points, but will not increase their depths. |
| PointGapDepth | Gets or sets the distance between series rows in a three-dimensional chart area. The unit of measurement is expressed as a percentage of the distance between data points in one row. |
| Rotation | Gets or sets the angle of rotation around the vertical axes for three-dimensional chart areas. |
| WallWidth | Gets or sets the width of the walls displayed in a three-dimensional chart area. The allowable range is 0 to 30 pixels. |