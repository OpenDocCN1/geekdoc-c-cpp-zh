
8. Use this code in the btnExit Click event.

```csharp
private void btnExit_Click(object sender, EventArgs e)
{
    MessageBox.Show("You ended up with " + bankRoll.ToString() + " points.", "Game Over",
        MessageBoxButtons.OK); this.Close();
}
```

When you exit, your final earnings are displayed in a message box.

9. Save and run the application (saved in Example 8-4 folder in LearnVCS\VCS Code\Class 8 folder).

See if you can become wealthy. Here's what I got after a few spins:

![](img/da3db8c23c9184c7b36b2733f0aad18a_777_0.png)

I'm quitting while I'm ahead! If you have time, try these things.

- A. Rather than display the three final pictures almost simultaneously, see if you can stop each picture from spinning at a different time. You'll need a few more Timer controls.
- B. Do something flashy when you win something!!
- C. See if you can figure out the logic I used to specify winning. See if you can show the one-buttoned bandit returns 95.3 percent of all the 'money' put in the machine. (Hint: there are 64 possible combinations of pictures, each one equally likely.) This is higher than what Vegas machines return. But, with truly random operation, Vegas is guaranteed their return. They can't lose!

## Randomly Sorting Integers

In many games, we have the need to randomly sort a sequence of integers. For example, to shuffle a deck of cards, we sort the integers from 0 to 51 (giving us 52 integers to represent the cards). To randomly sort the state names in a states/capitals game, we would randomize the values from 0 to 49.

Randomly sorting n integers is a common task. Here is a general method that does that task. The method has a single argument - n (the number of integers to be sorted). The method (SortIntegers) returns an integer array containing the random integers. The returned array is zero-based, returning random integers from 0 to n - 1, not 1 to n. If you need integers from 1 to n, just simply add 1 to each value in the returned array! The code is: public int[] SortIntegers(int n)

```csharp
{
   /*
   * Returns n randomly sorted integers 0 -> n - 1
   */
   int[] nArray = new int[n];
   int temp, s;
   Random sortRandom = new Random();
   // initialize array from 0 to n - 1
   for (int i = 0; i < n; i++)
   {
      nArray[i] = i;
   }
   // i is number of items remaining in list
   for (int i = n; i >= 1; i--)
   {
      s = sortRandom.Next(i);
      temp = nArray[s];
      nArray[s] = nArray[i - 1];
      nArray[i - 1] = temp;
   }
   return(nArray);
}
```

Look at the code, one number is pulled from the original sorted array and put at the bottom of the array. Then a number is pulled from the remaining unsorted values and put at the ‘new’ bottom. This selection continues until all the numbers have been sorted. This routine has been called a ‘one card shuffle’ because it’s like shuffling a deck of cards by pulling one card out of the deck at a time and laying it aside in a pile.

This method has a wide range of applications. We’ll use it in Exercise 8-1 to play Blackjack. I’ve used it to randomize the letters of the alphabet, scramble words in spelling games, randomize answers in multiple choice tests, and even playback compact disc songs in random order (yes, you can build a CD player with

## Example 8-5

## Random Integers

- 1. Start a new application. We want an application that randomly sorts a selected number of integers. Add a list box control, a numeric updown control and a button control to the form. The form should look

![](img/da3db8c23c9184c7b36b2733f0aad18a_784_0.png)

like this:

- 2. Set the following properties:

| Property | Value |
|---|---|
| Name | frmRandom |
| FormBorderStyle | SingleFixed |
| StartPosition | CenterScreen |
| Text | Random Sort |

| Property | Value |
|---|---|
| Name | lstValues |

| Property | Value |
|---|---|
| Name | nudValue |
| Maximum | 100 |
| Minimum | 2 |
| TextAlign | Right |
| Value | 2 |

| Property | Value |
|---|---|
| Name | btnSort |
| Text | &Sort Integers |

When done, my form looks like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_785_0.png)

- 3. Include the SortIntegers method: public int[] SortIntegers(int n)

```csharp
{
    /*
    * Returns n randomly sorted integers 0 -> n - 1
    */
    int[] nArray = new int[n];
    int temp, s;
    Random sortRandom = new Random();
    // initialize array from 0 to n - 1
    for (int i = 0; i < n; i++)
    {
        nArray[i] = i;
    }
    // i is number of items remaining in list
    for (int i = n; i >= 1; i--)
    {
        s = sortRandom.Next(i);
        temp = nArray[s];
        nArray[s] = nArray[i - 1];
        nArray[i - 1] = temp;
    }
    return(nArray);
}
```

- 4. Use this code in the btnSort Click event method: private void btnSort_Click(object sender, EventArgs e)

```csharp
{
    int arraySize = Convert.ToInt32(nudValue.Value);
    int[] integerArray = new int[arraySize];
    // Clear list box
    lstValues.Items.Clear();
    // sort integers
    integerArray = SortIntegers(arraySize);
    // display sorted integers
    for (int i = 0; i < arraySize; i++)
    {
        lstValues.Items.Add(integerArray[i].ToString());
    }
}
```

This code reads the value of the updown control establishes the array dimension and calls SortIntegers. The sorted values are displayed in the list box control.

- 5. Save and run the application (saved in Example 8-5 folder in LearnVCS\VCS Code\Class 8 folder). Try sorting different numbers of integers. Here's a couple of runs I did sorting 10 integers:

![](img/da3db8c23c9184c7b36b2733f0aad18a_786_0.png)

Notice you get different results every time you do a sort.

## Graphics Methods

We now know how to display graphics files (pictures) in Visual C# applications and how to do basic animations. Visual C# also offers a wealth of **graphics methods** that let us draw lines, rectangles, ellipses, pie shapes and polygons. With these methods, you can draw anything! These methods are provided by the **GDI+** (graphical device interface), an improved version of previous interfaces.

The graphics methods examined in this chapter are part of the Visual C# **Drawing** namespace. The methods are applied to **Graphics** objects. Using graphics objects is a little detailed, but worth the time to learn. There is a new vocabulary with many new objects to study. We'll cover every step. The basic approach to drawing with graphics objects will always be:

- Create a **Graphics** object
- Create **Pen** objects and **Brush** objects
- Draw to **Graphics** object using drawing methods
- Dispose of Pen and Brush objects when done with them
- Dispose of **Graphics** object when done with it

The process is like drawing on paper. You get your paper (graphics object) and your pens and brushes. You do all your drawing and coloring and then put your supplies away!

All the drawing methods we study are **overloaded** functions. Recall this means there are many ways to invoke a function, using different numbers and types of arguments. For each drawing method, we will look at one or two implementations of that particular method. You are encouraged to examine other implementations using the Visual C# on-line help facilities.

In this chapter, we will learn about **Graphics objects**, **Pen objects**, **Brush objects** and the use of **colors**. We'll learn how to draw **lines**, draw and fill **rectangles**, draw and fill **ellipses** and draw **pie segments**. We'll use these skills to build basic plotting packages and, in Chapter 9, a simple paintbrush program. Let's get started.

## Graphics Object

As mentioned, graphics methods (drawing functions) are applied to graphics objects. Graphics objects provide the “surface” for drawing methods and can be created using many of the Visual C# controls. The usual controls for graphics methods are the form, the picture box control, and the panel control. In this course, we will primarily use the panel control for. It provides a nicely “contained” drawing area.

There are two steps involved in creating a graphics object. We first declare the object (in the Drawing namespace) using the standard statement: Graphics myGraphics;

Placement of this statement depends on scope. Place it in a method for method level scope. Place it with other form level declarations for form level scope. Once declared, the object is created using the CreateGraphics method: myGraphics = hostControlName.CreateGraphics();

where HostControlName is the name of the control hosting the graphics object [the form (this), any other control (Name property)].

Once a graphics object is created, all graphics methods are applied to this object. Hence, to apply a drawing method named DrawingMethod to the myGraphics object, use: myGraphics.DrawingMethod(Arguments); where Arguments are any needed arguments.

There are two important drawing methods we introduce now. First, after all of your hard work drawing in a graphics object, there are times you will want to erase or clear the object. This is done with the Clear method: myGraphics.Clear(Color);

This statement will clear a graphics object and fill it with the specified Color. We will look at colors next. The usual color argument for clearing a graphics object is the background color of the host control, or: myGraphics.Clear(hostControlName.BackColor);

Once you are done drawing to an object and need it no longer, it should be properly disposed to clear up system resources. The syntax for disposing of our example graphics object uses the Dispose method: myGraphics.Dispose();

All graphics methods use the client coordinates of the hosting control:

![](img/da3db8c23c9184c7b36b2733f0aad18a_792_0.png)
