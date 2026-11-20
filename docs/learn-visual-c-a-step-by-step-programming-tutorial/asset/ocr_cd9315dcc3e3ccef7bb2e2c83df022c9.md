# # Point Structure

We will look at graphics methods that draw line and curve segments by connecting points. These methods use a concept known as a **point structure** to define each connected point. This structure (in the is similar to the rectangle structure studied in Chapter 8. The point structure has just two properties: X, the horizontal coordinate, and Y, the vertical coordinate.

There are two steps involved in creating a **point** structure. We first declare the structure using the standard statement: **Point myPoint;**

Placement of this statement depends on scope. Place it in a method for method level scope. Place it with other form level declarations for form level scope. Once declared, the structure is created using the **Point** constructor: **myPoint = new Point(x, y);**

where x and y are the desired coordinates (in pixels).

You can change the structure's properties at any time in code: **myPoint.X = newX; myPoint.Y = newY;**

where **newX** and **newY** represent new values for the respective properties.

More often than not, we work with arrays of point structures. This lets us define many points for drawing purposes. To declare an array of 30 such points, we use: **Point[] myPoints = new Point[30];**

To change the coordinates of element 15 of this array, we use: **myPoints[15].X = newX; myPoints[15].Y = newY;**