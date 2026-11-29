
## SECTION 06

### EXPLORING BEVELS

SECTION 06 | EXPLORING BEVELS

### 0 BEVEL! MY BEVEL!

Before we get too far along, I want to discuss naming conventions with regard to the different software used in the industry. Each software uses its own naming conventions for tools, commands, UI widgets, and more. With this being a software agnostic guide, I want to make sure it's clear when I talk about the **Bevel** tool.

Some common names used for what my software of choice calls the **Bevel** tool are Chamfer, Fillet, and Extrude. Whatever your software calls it, I'll be using the name **Bevel** throughout this book to avoid confusion and allow us to all be on the same page.

Here is a quick run down of what the **Bevel** tool does when used on polygons, edges and vertices.

### 01. POLYGON BEVEL

The **Polygon Bevel** tool performs a shift (sometimes referred to as Offset) and an inset (sometimes referred to as Scale) on the selected polygons. Shift pushes the polygons away from their starting positions, and Inset scales the polygons. New polygons are created to bridge the gaps that would be left by moving the original polygons from their starting positions.

The Polygon Bevel **Group** option (sometimes referred to as **Keep Faces Together**) treats the entire contiguous polygon selection as a single polygon. I keep this option enabled 99.9% of the time.

### 02. EDGE BEVEL

When applying an **Edge Bevel**, selected edges widen into quad strips of a uniform, specified width. New polygons are centered over the original edge and are oriented with the average normal of the two polygons on either side. Surrounding polygons remain in their same plane, simply shrinking on their affected edges.

### 03. VERTEX BEVEL

**Vertex Bevel** replaces the selected vertex with a vert for each edge connected to the selected vertex. These new verts are moved away from the original position.

Whatever your software of choice calls the **Bevel** tool, get ready to put it to use.

![](img/f15bf656597af1416b591889faf921bd_83_0.png)

![](img/f15bf656597af1416b591889faf921bd_83_1.png)

![](img/f15bf656597af1416b591889faf921bd_83_2.png)

![](img/f15bf656597af1416b591889faf921bd_83_3.png)

SECTION 06 | EXPLORING BEVELS

### THE AMAZING ALL-QUAD LOOP CREATOR

One of the greatest features of the Bevel tool is its ability to create all-quad polygon loops. These loops are automatically produced when selected polygons are beveled using the Bevel tool. Really let that fact saturate and stew around in your head for a minute.

Good topology, especially the topology for characters and meshes that will deform, is all about edge and poly loops. Using the Bevel tool, we are armed with the amazing ability to produce all-quad loops with a single click of a button.

It doesn't matter what the polygon configuration is, or how many polygon islands you have selected. The simple fact is, an all-quad loop will be created every time you bevel the selected polygons. This makes the Bevel tool my go to tool more often than any other tool in my arsenal. With the power of the Bevel tool and the Spin Edge command, configuring topology is a simple task.

In the image below, the lighter polygons on the left were all selected and beveled at the same time using a zero-shift value and a small inset value. The resulting topology is shown on the right.

There are other ways of inserting all-quad polygon loops into the topology of a mesh, but I find this method to be the most efficient. We'll be taking advantage of this amazing feature of the bevel tool throughout the lessons in this section. For now, I want you to think about a time when the Bevel tool's ability to create all-quad loops could have come in handy.

![](img/f15bf656597af1416b591889faf921bd_84_0.png)

SECTION 06 | EXPLORING BEVELS

![](img/f15bf656597af1416b591889faf921bd_85_0.png)

### HOLD FAST

Another great use for the Bevel tool is generating hold edges. Although there are many tools that can quickly cut in additional edges, sometimes the Bevel tool is quicker and all that is needed.

Cutting in a couple hold edges into the SubD cylinder in the image on the top could easily be accomplished with tools like Add Loop, Edge Slice or Loop Slice. But the Bevel tool can also be used by selecting the center polygon loop and applying a bevel. Edges on both sides of the selection will be created forming perfect hold edges.

I like the fact that the Bevel tool will create hold edges on each side of a polygon loop selection equal distances from the boundary edges. While Loop Slice has the option to create symmetrical cuts, the Bevel tool used on polygon loop selections does this automatically.

![](img/f15bf656597af1416b591889faf921bd_85_1.png)

Another reason I use the Polygon Bevel tool in situations like this is to limit the number of tools I use while I model. I try and get the most out of each tool I use, which frees me from wading through a large list of options when trying to problem solve.

Adding several hold edges to the simple SubD cube on the left was easy using the "Square" edge shape option for the Edge Bevel tool. Just like the last example, I could have used Add Loop, Edge Slice or Loop Slice, but Edge Bevel performed the task quickly.

So, we now know that the Bevel tool can be used to create all-quad loops around polygon selections and can also be used to create hold edges. As my friends from the 80's used to always say, *“knowing is half the battle.”*

So, let's put the Bevel tool into action.

SECTION 06 | EXPLORING BEVELS

![](img/f15bf656597af1416b591889faf921bd_86_0.png)

![](img/f15bf656597af1416b591889faf921bd_86_1.png)

![](img/f15bf656597af1416b591889faf921bd_86_2.png)

![](img/f15bf656597af1416b591889faf921bd_86_3.png)

### EXPLORING BEVELS | 01

Since we just covered hold edges, I thought we could practice using them in our first bevel exercise. The technique shared in this lesson is a quick way to create a simple tooth mesh.

- **Step 01:** Create a rectangular box using the **Cube** tool.
- **Step 02:** Select the bottom polygon and shift it down using the **Bevel** tool.
- **Step 03:** Subdivide the mesh using the **Subdivide** command.

Subdividing polygons recursively splits the selected polygons into smaller polygons. A single subdivision increases the polygon count by a factor of four, dividing each quad polygon into four smaller polygons.

- **Step 04:** Convert the polygonal mesh into a **SubD** mesh.

As you can see, the top of the tooth mesh is rounder than the base. The bottom of the tooth retained its shape because of the hold edges we created.

**Note:** In **Step 02**, we could have simply cut in a new edge loop, but I want to get you using the **Bevel** tool.

![](img/f15bf656597af1416b591889faf921bd_86_4.png)

### MAKE IT SIMPLE.

### PRACTICE WHAT YOU'VE LEARNED

Time to start practicing with the **Bevel** tool. Make a few teeth using the technique above and then explore other shapes you can create by adding hold edges using the **Bevel** tool. You'll be surprised at how useful this technique can be.

When you have a full set of teeth, return to the guide and continue to the next lesson.

![](img/f15bf656597af1416b591889faf921bd_86_5.png)

SECTION 06 | EXPLORING BEVELS

![](img/f15bf656597af1416b591889faf921bd_87_0.png)

![](img/f15bf656597af1416b591889faf921bd_87_1.png)

### EXPLORING BEVELS | 02

Here is a quick technique for adding a fingernail to your characters digits. Be sure to take note of the topology created when using the Bevel tool.

- **Step 01:** Create a box using the Cube tool.
- **Step 02:** Subdivide the cube and then select the top two polygons shown in the image.
- **Step 03:** Shift and inset the selected polygons using the Bevel tool.

Notice the all-quad loop created. *Nice*!

![](img/f15bf656597af1416b591889faf921bd_87_2.png)

![](img/f15bf656597af1416b591889faf921bd_87_3.png)

- **Step 04:** Shift the selected polygons back to where they were originally using the Bevel tool.
- **Step 05:** Select the front two nail polys and shift them out a little using the Bevel tool.
- **Step 06:** Convert the polygonal mesh into a SubD mesh.

If you're creating nails on your character, remember that you can create all of them at once using this technique. It's a massive time saver.

![](img/f15bf656597af1416b591889faf921bd_87_4.png)

![](img/f15bf656597af1416b591889faf921bd_87_5.png)

![](img/f15bf656597af1416b591889faf921bd_87_6.png)

### POLYGON LOOPS ENCOUNTERED.

### PRACTICE WHAT YOU'VE LEARNED

Ready to practice making nails? Create at least ten nails and you'll be ready to move on. While you're practicing, think about what else this technique can be used for.

When you have a full set of nails, return to the guide and continue to the next lesson.
