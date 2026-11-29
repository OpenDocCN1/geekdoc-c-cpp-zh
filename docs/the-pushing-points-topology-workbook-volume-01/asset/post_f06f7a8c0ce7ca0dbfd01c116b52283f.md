
## SECTION 04 | SPINNING EDGES

![](img/f15bf656597af1416b591889faf921bd_62_0.png)

![](img/f15bf656597af1416b591889faf921bd_62_1.png)

![](img/f15bf656597af1416b591889faf921bd_62_2.png)

![](img/f15bf656597af1416b591889faf921bd_62_3.png)

![](img/f15bf656597af1416b591889faf921bd_62_4.png)

![](img/f15bf656597af1416b591889faf921bd_62_5.png)

![](img/f15bf656597af1416b591889faf921bd_62_6.png)

### SPINNING EDGES | 10

Spinning edges to redirect polygon flow is a great way to cut shapes into your topology. In this exercise, the following steps produce a perfect ring polygon loop.

- **Step 01:** Locate the polygons you'd like to reconfigure.

- **Step 02:** Select the four corner edges based on your experience from the *Spinning Edges | 02* exercise.

- **Step 03:** Use the **Spin Edge** tool to rotate the edge. A ring polygon loop is created.

- **Step 04:** Select all of the polygons that make up the ring as well as the polygons inside the ring.

- **Step 05:** Use **Radial Align** to reshape the selected polygons into a circular shape.

The **Radial Align** tool moves the verts that make up the selected geometry along a circle. If your software doesn't have a similar tool, manually adjust the topology to mimic the results of Radial Align.

- **Step 06:** Add additional edge loops to refine the ring shape. Tools such as **Bevel**, **Add Loop**, and **Loop Slice** can all tackle this process.

With just a few steps, cutting ring shape polygon flow into your topology can be accomplished.

### PRACTICE WHAT YOU'VE LEARNED

Cutting rings into your mesh can be useful on many 3D assets. Practice this technique several times so that you can put it into use on future projects.

Once you are finished, return to the guide and continue to the next lesson.

## SECTION 04 | SPINNING EDGES

![](img/f15bf656597af1416b591889faf921bd_63_0.png)

### SPINNING EDGES | 11

I often find myself needing to cut letters and numbers into the topology of my meshes. With the practice you’ve put in, you already have the knowledge to accomplish this trivial task. In this example, we’ll cut in the letter B to get a quick look at just how easy the process is.

- **Step 01:** Locate the polygons you'd like to reconfigure.

- **Step 02:** Select the edges you'd like to spin to reconfigure the polygon flow.

- **Step 03:** Use the Spin Edge tool to rotate the edges.

- **Step 04:** Add additional edge loops and adjust the placement of the verts to refine the shape of the B.

You can also continue to refine the topology by removing the three-edge poles that we created during the spinning process if you so desire.

![](img/f15bf656597af1416b591889faf921bd_63_1.png)

![](img/f15bf656597af1416b591889faf921bd_63_2.png)

### PRACTICE WHAT YOU'VE LEARNED

Get ready for some fun practice. Before moving forward, spend time cutting in every letter in the alphabet. That’s right, all twenty-six letters! When you have successfully created the alphabet in your topology, follow it up with numbers. Don’t skip over any letters or numbers and by the time you’re done, you’ll be a spinning superstar. Once you are finished, return to the guide and continue to the next lesson.

## SECTION 04 | SPINNING EDGES

![](img/f15bf656597af1416b591889faf921bd_64_0.png)

### SPINNING EDGES | 12

For the final spinning exercise I thought it would be fun to create a base mesh for an ear, starting with two quad polygons. This is the process I use when creating the majority of my characters' ears, regardless of the style of character.

- **Step 01:** Locate the two quad polygons you'd like to use to build an ear.

- **Step 02:** Use the **Bevel** tool three times to inset three polygon loops.

- **Step 03:** Select the edge shown in the image, and use the **Spin Edge** tool to rotate the edge.

- **Step 04:** As you can see, the letter “**g**” or the number “**9**” has been configured into the topology. This makes for a great start for the natural spiral shape of an ear. Adjust the topology as seen in the image.

- **Step 05:** Select the “**g**” shape polygons and shift them away from the surface using the **Bevel** tool.

- **Step 06:** Adjust the verts to refine the shape of the ear.

With just a few steps, creating the topology for an ear can be a trivial task. Take note that the ear was built inside the same areas the two polygons were located without affecting the area around them.

![](img/f15bf656597af1416b591889faf921bd_64_1.png)

### PRACTICE WHAT YOU'VE LEARNED

This is the final spinning exercise. Practice making several ears using this technique, and you'll be ready to continue.

Once you are finished, return to the guide.

![](img/f15bf656597af1416b591889faf921bd_64_2.png)

## SECTION 04 | SPINNING EDGES

### YOU CAME. YOU SPUN. YOU CONQUERED.

For many artists, spinning edges is a mystery. I've often heard **Spin Edge** referred to as the devil's command but having successfully made it through this section of the book, you should have full control of spinning edges.

There are a few things to remember about this power command. Spinning an edge does not affect the vertex IDs or Edge IDs and although spinning an edge might appear to affect the bordering topology on a SubD mesh, it doesn't. There are three possible positions for an edge that separates two quads but only two outcomes when spinning an edge between two triangles.

![](img/f15bf656597af1416b591889faf921bd_65_0.png)

![](img/f15bf656597af1416b591889faf921bd_65_1.png)

Although you can spin multiple edges at the same time, as we've seen throughout the lessons in this section, it's not a good idea to spin multiple edges that share the same vert(s).

Stop for a minute and take in just how much material you've covered so far. You've expanded your problem-solving abilities by adding these modeling techniques to your skillset. Remember to put them into practice as often as you can to not only work more efficiently, but to continue to work them into your muscle memory.

You're well on your way to mastering the topology of SubD meshes. Let's continue to the next section of the book.

## SECTION 05

### MANAGING POLES

## SECTION 05 | MANAGING POLES

### TO THE POLES!

Poles get a bad rap. They are the zombies of the topology world. It’s common to hear artists stating that poles are bad and should always be avoided. As I stated earlier, I don’t agree with this ideology. I believe you should be strategic with where poles are placed within the topology of your mesh to avoid issues. I also recommend minimizing the number of poles in the topology of your mesh and to try and avoid poles with more than five edges.

There are other recommendations that we’ll cover in this section such as avoiding poles on surface edges and minimizing the poles that are connected to other poles. Just remember, poles play an important role in polygon flow and unlike triangles and n-gons, managing poles doesn’t always mean removing them.

Just to recap, a pole is a vert that connects less than or more than four edges. While pole topology is an important aspect to creating good topology in SubD meshes, improper placement of a pole can result in pinching when smoothed. It can also create dents, dings and dimples in the surface, most notably in shiny, reflective surfaces.

**WITHOUT POLES, I WOULDN'T BE ABLE TO KEEP MY POLYCOUNT LOW, MY CHARACTERS WOULDN'T DEFORM PROPERLY DURING ANIMATION AND CUTTING IN DETAILS WHILE MODELING WOULD BE MORE INVOLVED.**

In this section, we’ll explore moving poles, reducing the number of edges connected to poles and much more.

Let’s begin.

![](img/f15bf656597af1416b591889faf921bd_67_0.png)

## SECTION 05 | MANAGING POLES

![](img/f15bf656597af1416b591889faf921bd_68_0.png)

![](img/f15bf656597af1416b591889faf921bd_68_1.png)

![](img/f15bf656597af1416b591889faf921bd_68_2.png)

![](img/f15bf656597af1416b591889faf921bd_68_3.png)

![](img/f15bf656597af1416b591889faf921bd_68_4.png)

### MANAGING POLES | 01

Poles positioned on surface edges are not ideal. They can cause dents and dings in the surface shading and can make for much more work when adding edge loops. There are two options for resolving this type of issue; moving the pole or removing it. In this exercise we’ll look at both options.

- **Step 01:** Locate poles that are on surface edges. This example has two; a 3-edge pole and a 5-edge pole.

- **Step 02:** Select one of the edges that are connected to the 5-edge pole.

- **Step 03:** Use the **Spin Edge** tool to rotate the edge. This moves the 5-edge pole off of the surface edge.

- **Step 04:** Spin the edge again. This removes the 5-edge pole.

- **Step 05:** Select one of the edges that are connected to the 3-edge pole.

- **Step 06:** Use the **Spin Edge** tool to rotate the edge.

- **Step 07:** Spin the edge again. This removes the 3-edge pole.

The surface edge no longer has poles, which removes the possibility of shading issues at render time. One of my top suggestions when discussing poles is to always avoid placing them on surface edges. They are easy to reposition, so I recommend taking the time to manage them on every SubD mesh you create.

![](img/f15bf656597af1416b591889faf921bd_68_5.png)

### PRACTICE WHAT YOU'VE LEARNED

Practice moving and removing poles from surface edges using your knowledge and experience with spinning edges. Once you are finished, return to the guide.
