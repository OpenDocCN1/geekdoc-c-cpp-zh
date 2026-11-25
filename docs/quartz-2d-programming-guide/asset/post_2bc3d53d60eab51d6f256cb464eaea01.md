
- Filling In a Callbacks Structure 190
- Creating a PostScript Converter Object 191
- Creating Data Provider and Data Consumer Objects 191
- Performing the Conversion 191

## Chapter 16 Text 193

- How Quartz 2D Draws Text 193
- Controlling How Text Looks 194
- Drawing Text 195
- Measuring Text Before Drawing 198
- Copying Font Variations 199
- PostScript Fonts 199

## Glossary 201

## Document Revision History 203

## Figures, Tables, and Listings

## Chapter 1 Overview of Quartz 2D 19

- Figure 1-1 The painter's model 20
- Figure 1-2 Quartz drawing destinations 21
- Figure 1-3 Opaque data types are the basis of drawing primitives in Quartz 2D 22
- Figure 1-4 The Quartz coordinate system 24
- Figure 1-5 Modifying the coordinate system creates a mirrored image. 26
- Table 1-1 Parameters that are associated with the graphics state 24

## Chapter 2 Graphics Contexts 29

- Figure 2-1 A view in the Cocoa framework that contains Quartz drawing 30
- Figure 2-2 A PDF created by using CGPDFContextCreateWithURL 32
- Figure 2-3 An image created from a bitmap graphics context and drawn to a window graphics context 39
- Figure 2-4 A comparison of aliased and anti-aliasing drawing 41
- Table 2-1 Pixel formats supported for bitmap graphics contexts 39
- Listing 2-1 Drawing to a window graphics context 30
- Listing 2-2 Calling CGPDFContextCreateWithURL to create a PDF graphics context 32
- Listing 2-3 Calling CGPDFContextCreate to create a PDF graphics context 33
- Listing 2-4 Drawing to a PDF graphics context 34
- Listing 2-5 Creating a bitmap graphics context 37
- Listing 2-6 Drawing to a bitmap graphics context 38

## Chapter 3 Paths 43

- Figure 3-1 Quartz supports path-based drawing 43
- Figure 3-2 A path that contains two shapes, or subpaths 44
- Figure 3-3 A clipping area contains drawing 44
- Figure 3-4 Multiple paths; each path contains a randomly generated circle 46
- Figure 3-5 Defining an arc with two tangent lines and a radius 46
- Figure 3-6 Multiple paths; each path contains a randomly generated curve 47
- Figure 3-7 A cubic Bézier curve uses two control points 48
- Figure 3-8 A quadratic Bézier curve uses one control point 48
- Figure 3-9 Multiple paths; each path contains a randomly generated ellipse 49
- Figure 3-10 Multiple paths; each path contains a randomly generated rectangle 50
- Figure 3-11 Examples of line dash patterns 53
- Figure 3-12 Concentric circles filled using different fill rules 55
- Figure 3-13 The rectangles painted in the foreground 56
- Figure 3-14 The rectangles painted in the background 56
- Figure 3-15 Rectangles painted using normal blend mode 57
- Figure 3-16 Rectangles painted using multiply blend mode 57
- Figure 3-17 Rectangles painted using screen blend mode 58
- Figure 3-18 Rectangles painted using overlay blend mode 58
- Figure 3-19 Rectangles painted using darken blend mode 59
- Figure 3-20 Rectangles painted using lighten blend mode 59
- Figure 3-21 Rectangles painted using color dodge blend mode 60
- Figure 3-22 Rectangles painted using color burn blend mode 60
- Figure 3-23 Rectangles painted using soft light blend mode 61
- Figure 3-24 Rectangles painted using hard light blend mode 61
- Figure 3-25 Rectangles painted using difference blend mode 62
- Figure 3-26 Rectangles painted using exclusion blend mode 62
- Figure 3-27 Rectangles painted using hue blend mode 63
- Figure 3-28 Rectangles painted using saturation blend mode 63
- Figure 3-29 Rectangles painted using color blend mode 64
- Figure 3-30 Rectangles painted using luminosity blend mode 64
- Table 3-1 Parameters that affect how Quartz strokes the current path 52
- Table 3-2 Line join styles 52
- Table 3-3 Line cap styles 53
- Table 3-4 Functions that stroke paths 54
- Table 3-5 Functions that fill paths 55
- Table 3-6 Functions that clip the graphics context 65
- Listing 3-1 Setting up a circular clip area 65

## Chapter 4 Color and Color Spaces 67

- Figure 4-1 Applying a BGR and an RGB color profile to the same image 68
- Figure 4-2 A comparison of large rectangles painted using various alpha values 68
- Figure 4-3 A comparison of global alpha values 69
- Figure 4-4 A CMYK fill color and an RGB stroke color 72
- Table 4-1 Color values in different color spaces 67
- Table 4-2 Color-setting functions 72

## Chapter 5 Transforms 75

- Figure 5-1 Applying scaling and rotation 75
- Figure 5-2 An image that is not transformed 76
- Figure 5-3 A translated image 77
- Figure 5-4 A rotated image 77
- Figure 5-5 A scaled image 78
- Figure 5-6 An image that is translated and rotated 79
- Figure 5-7 An image that is translated, scaled, and then rotated 79
- Figure 5-8 An image that is rotated, scaled, and then translated 80
- Table 5-1 Affine transform functions for translation, rotation, and scaling 81

## Chapter 6 Patterns 85

- Figure 6-1 A pattern drawn to a window 85
- Figure 6-2 A pattern cell 85
- Figure 6-3 Pattern cells with black rectangles drawn to show the bounds of each cell 86
- Figure 6-4 Spacing between pattern cells 86
- Figure 6-5 A scaled pattern cell 87
- Figure 6-6 A rotated pattern cell 87
- Figure 6-7 A translated pattern cell 88
- Figure 6-8 A colored pattern has inherent color 88
- Figure 6-9 A stencil pattern does not have inherent color 88
- Figure 6-10 A stencil pattern cell 96
- Listing 6-1 A drawing callback that draws a colored pattern cell 91
- Listing 6-2 Creating a base pattern color space 91
- Listing 6-3 The CGPatternCreateFunction prototype 92
- Listing 6-4 A function that paints a colored pattern 93
- Listing 6-5 A drawing callback that draws a stencil pattern cell 96
- Listing 6-6 Code that creates a pattern color space for a stencil pattern 96
- Listing 6-7 Code that sets opacity for a colored pattern 97
- Listing 6-8 A function that paints a stencil pattern 98

## Chapter 7 Shadows 101

- Figure 7-1 A shadow 101
- Figure 7-2 A shadow with no blur and another with a soft edge 101
- Figure 7-3 A colored shadow and a gray shadow 103
- Listing 7-1 A function that sets up shadows 103

## Chapter 8 Gradients 105

- Figure 8-1 An axial gradient along a 45 degree axis 105
- Figure 8-2 An axial gradient created with seven locations and colors 106
- Figure 8-3 A radial gradient that varies between two circles 106
- Figure 8-4 A radial gradient created by varying only the alpha component 107
- Figure 8-5 A radial gradient that varies between a point and a circle 107
- Figure 8-6 Nested radial gradients 108
- Figure 8-7 Extending an axial gradient 109
- Figure 8-8 Extending a radial gradient 110
- Figure 8-9 A radial gradient painted using a CGGradient object 112
- Figure 8-10 An axial gradient with three locations 113
- Figure 8-11 An axial gradient that is clipped and painted 115
- Figure 8-12 A radial gradient creating using a CGShading object 120
- Table 8-1 Differences between CGShading and CGGradient objects 109
- Listing 8-1 Creating a CGGradient object 111
- Listing 8-2 Painting an axial gradient using a CGGradient object 111
- Listing 8-3 Painting a radial gradient using a CGGradient object 111
- Listing 8-4 The variables used to create a radial gradient by varying alpha 112
- Listing 8-5 The variables used to create a gray gradient 112
- Listing 8-6 Computing color component values 116
- Listing 8-7 Creating a CGFunction object 116
- Listing 8-8 Creating a CGShading object for an axial gradient 117
- Listing 8-9 Adding a semicircle clip to the graphics context 118
- Listing 8-10 Releasing objects 118
- Listing 8-11 Painting an axial gradient using a CGShading object 118
- Listing 8-12 Computing color component values 121
- Listing 8-13 Creating a CGShading object for a radial gradient 121
- Listing 8-14 Code that releases objects 122
- Listing 8-15 A routine that paints a radial gradient using a CGShading object 122

## Chapter 9 Transparency Layers 125

- Figure 9-1 Three circles as a composite in a transparency layer 125
- Figure 9-2 Three circles painted as separate entities 126
- Figure 9-3 Three rectangles painted to a transparency layer 127
- Listing 9-1 Painting to a transparency layer 127

## Chapter 10 Data Management in Quartz 2D 129

- Figure 10-1 Moving data to and from Quartz 2D in Mac OS X 130
- Table 10-1 Functions that move data into Quartz 2D 131
- Table 10-2 Functions that move data out of Quartz 2D 132

## Chapter 11 Bitmap Images and Image Masks 135

- Figure 11-1 Bitmap images 135
- Figure 11-2 32-bit and 16-bit pixel formats for CMYK and RGB color spaces in Quartz 2D 139
- Figure 11-3 A subimage created from a larger image 141
- Figure 11-4 An image, a subimage taken from it and drawn so it's enlarged 141
- Figure 11-5 The original image 144
- Figure 11-6 An image mask 144
- Figure 11-7 The image that results from applying the image mask to the original image 145
- Figure 11-8 The image that results from masking the original image with an image 146
- Figure 11-9 Chroma key masking 146
- Figure 11-10 The original image 147
- Figure 11-11 An image with light to midrange brown colors masked out 148
- Figure 11-12 An image after masking colors from dark brown to black 148
- Figure 11-13 An image drawn after masking a range of colors and setting a fill color 149
- Figure 11-14 A masking image 150
- Figure 11-15 An image drawn to a context after clipping the content with an image mask 150
- Figure 11-16 An image drawn to a context after clipping the content with an image 151
