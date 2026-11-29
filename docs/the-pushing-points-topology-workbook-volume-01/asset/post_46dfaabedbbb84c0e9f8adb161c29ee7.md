
## SECTION 05 | MANAGING POLES

![](img/f15bf656597af1416b591889faf921bd_69_0.png)

### MANAGING POLES | 02

Poles containing more than five edges should be avoided in most situations. In this lesson, we'll take a look at a couple examples of spinning edges to reduce the edge count on a 6-edge pole.

- **Step 01:** Locate the 6-edge pole you'd like to reconfigure.
- **Step 02:** Study the topology and select an edge that you want to spin.
- **Step 03:** Use the **Spin Edge** tool to rotate the edge. The 6-edge pole is now reduced to a 5-edge pole.

While there is no “correct” answer to which edge you should rotate away from the pole, there is a significant difference between the two examples shown.

The first example produced the result we were after, but in doing so, two new 5-edge poles were created. In the second example, we reduced the 6-edge pole down to a 5-edge pole without introducing any new poles.

When selecting an edge, be mindful that you aren’t introducing potential problems while tackling your current issue.

![](img/f15bf656597af1416b591889faf921bd_69_1.png)

### PRACTICE WHAT YOU'VE LEARNED

We are in slightly new territory with spinning edges when poles are thrown into the mix. Be sure to practice reducing the number of edges on poles with varying edge counts. Also remember to explore spinning different edges and study the results of the topology after each attempt.

Once you are finished, return to the guide and continue to the next lesson.

![](img/f15bf656597af1416b591889faf921bd_70_0.png)

![](img/f15bf656597af1416b591889faf921bd_70_1.png)

### MANAGING POLES | 03

Not all poles are bad; sometimes they just need to be moved to a new area in the mesh.

“Chasing” poles to new locations is a common practice when modeling and not the most efficient way to reconfigure the topology of a mesh.

This lesson uses spinning edges to relocate a 3-edge pole. With all your spinning experience this should be quick and easy.

![](img/f15bf656597af1416b591889faf921bd_70_2.png)

![](img/f15bf656597af1416b591889faf921bd_70_3.png)

- **Step 01:** Locate the pole you’d like to chase.
- **Step 02:** Select an edge on the side of the pole closest to the direction you want to move toward.
- **Step 03:** Use the **Spin Edge** tool to rotate the edge. The pole will move to the next set of polygon loops.
- **Step 04:** Just like in **Step 02**, select an edge on the side of the pole closest to the direction you want to move toward.
- **Step 05:** Use the **Spin Edge** tool to rotate the edge. The pole will move to the next set of polygon loops.

![](img/f15bf656597af1416b591889faf921bd_70_4.png)

![](img/f15bf656597af1416b591889faf921bd_70_5.png)

Repeat the process for **Step 06** and **Step 07**.

The pole has been chased from one side of the topology to the other with just a few spins.

![](img/f15bf656597af1416b591889faf921bd_70_6.png)

![](img/f15bf656597af1416b591889faf921bd_70_7.png)

### PRACTICE WHAT YOU'VE LEARNED

Practice chasing poles across your meshes.

Once you are finished, return to the guide and continue to the next lesson.

### MANAGING POLES | 04

Sometimes moving a 3-edge pole won't solve the problem and removing it is the better option. This simple technique just might be what is needed.

- **Step 01:** Locate the 3-edge pole you'd like to remove.
- **Step 02:** Select one of the inner edges on the quad polygon that sits in the middle of three quads.
- **Step 03:** Use the Spin Edge tool to rotate the edge. This will create a Black Dot.
- **Step 04:** Select the two edges connected to the Black Dot.
- **Step 05:** Delete/Remove the selected edges.

The 3-edge pole has been removed from the mesh.

### PRACTICE WHAT YOU'VE LEARNED

You should have this technique down with all the spinning you've done, but it can't hurt to run through this a few times before continuing.

Once you are finished, return to the guide and continue to the next lesson.

![](img/f15bf656597af1416b591889faf921bd_71_0.png)

![](img/f15bf656597af1416b591889faf921bd_72_0.png)

### MANAGING POLES | 05

Poles are often found on the center line of symmetrical meshes. I believe there is never a time where a pole should be on the center line of a character mesh, and that there should always be a quad loop on either side of the center line.

One solution for resolving a symmetrical pole is to place a quad loop in the middle of the pole. Let’s take a look.

- **Step 01:** Locate the symmetrical pole you want to resolve.
- **Step 02:** Select the edge loop that runs through the center of the pole.
- **Step 03:** Use the **Edge Bevel** tool to create a new quad loop.
- **Step 04:** Cut a new set of edges through the two 5-gons using the **Edge Slice** tool to create an all-quad mesh.

The symmetrical pole has been removed from the mesh.

![](img/f15bf656597af1416b591889faf921bd_72_1.png)

> GO WITH THE FLOW.

![](img/f15bf656597af1416b591889faf921bd_72_2.png)

### PRACTICE WHAT YOU’VE LEARNED

We haven’t had that much practice with the Edge Bevel tool, so be sure to practice this exercise several times before moving forward.

Once you are finished, return to the guide and continue to the next lesson.

![](img/f15bf656597af1416b591889faf921bd_73_0.png)

### MANAGING POLES | 06

This exercise uses an alternate method for removing a symmetrical pole.

- **Step 01:** Locate the symmetrical pole you want to resolve.
- **Step 02:** Cut a new set of edges through the top, middle and bottom portion of the configuration using the **Edge Slice** tool. This will produce eight triangles. Since eight is an even number, we know that the eight triangles are simply four quads in disguise.
- **Step 03:** Select the four edges that make up the center “X” configuration. They are also the four edges that are positioned between the triangle pairs.
- **Step 04:** Delete/Remove the selected edges to create an all-quad mesh.

![](img/f15bf656597af1416b591889faf921bd_73_1.png)

DON'T THINK SO MUCH.
JUST LET IT FLOW.

### PRACTICE WHAT YOU'VE LEARNED

It's a good idea to practice creating additional triangles and then merging triangle pairs into quads. It's a quick process and can be an easy way out of tricky topology issues.

Once you are finished, return to the guide and continue to the next lesson.

![](img/f15bf656597af1416b591889faf921bd_74_0.png)

### MANAGING POLES | 07

This method for solving a symmetrical pole uses a new tool as well as a few familiar ones.

- **Step 01:** Locate the symmetrical pole you want to resolve.
- **Step 02:** Select the center vert that all the edges in the pole are connected to.
- **Step 03:** Bevel the selected vert using the **Vertex Bevel** tool. Seven n-gons will be created.
- **Step 04:** Select the edges in the center of the configuration.
- **Step 05:** Delete/Remove the selected edges.
- **Step 06:** Select the n-gon that was created in **Step 05** and use the **Spikey Tool** to create eight triangles that share a center vert.
- **Step 07:** Select the four edges that make up the center “X” configuration. They are also the four edges that are positioned between the triangle pairs.
- **Step 08:** Delete/Remove the selected edges.

Some of the steps in this lesson should look very familiar to you. It’s no accident that I’m having you repeat some of the same steps throughout this book.

It’s this repetition that is going to make the information stick. Soon you’ll know it like the back of your hand.

![](img/f15bf656597af1416b591889faf921bd_74_1.png)

### PRACTICE WHAT YOU'VE LEARNED

Another lesson completed. It’s time to put it into practice.

> “An amateur practices until he can do a thing right, a professional practices until he can’t do it wrong.”

Once you are finished, return to the guide and continue to the next lesson.
