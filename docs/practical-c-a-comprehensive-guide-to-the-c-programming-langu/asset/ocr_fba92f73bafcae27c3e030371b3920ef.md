# 3.13.15 THE SVG (SCALABLE VECTOR GRAPHICS) FORMAT

# What is SVG?

SVG stands for Scalable Vector Graphics, an XML-based vector image format for two-dimensional graphics with support for interactivity and animation. Developed by the World Wide Web Consortium (W3C) in 2001, SVG has become a popular choice for graphics on the web due to its scalability and flexibility.

Unlike raster graphics (e.g., JPEG, PNG), which are made up of a fixed set of pixels, SVGs are composed of scalable vectors. These vectors consist of paths, shapes, and fills defined by mathematical equations. This means SVGs maintain their high quality at any scale or resolution, making them ideal for responsive web design.

# Structure of SVG Files

SVG files are text-based and can be edited directly in a text editor. The syntax is XML, so it's both human-readable and machine-readable.

An SVG file begins with an `<svg>` tag, and all shapes, lines, and other elements are contained within this tag. SVG elements include `<rect>` for rectangles, `<circle>` for circles, `<line>` for straight lines, `<polyline>` for non-closed shapes, `<polygon>` for closed shapes, and `<path>` for complex shapes.

Each of these elements can have attributes for positioning (like `x`, `y`, `cx`, `cy`, etc.), dimensions (`width`, `height`, `r` for radius), and styling (like `fill`, `stroke`, `stroke-width`).

Here's an example of an SVG image: