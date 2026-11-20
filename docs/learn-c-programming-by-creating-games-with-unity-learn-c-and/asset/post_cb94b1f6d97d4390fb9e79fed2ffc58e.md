
Please add the following code at the beginning of the class:

```
string lastName = "Blog";
```

Modify the function called sayHello as follows:

```
void sayHello(string name)
{
//print ("Hello " + name);
print ("Hello " + name + ""+lastName);
}
```

In the previous code, the variable lastName is added at the end of the new message.

If you save your code and play the scene, you should see the message appear in the Console window.

Note that, in this case, the variable because it is declared outside any method and therefore accessible throughout the class, is called a member variable.

## Creating your first class

In the previous section, we created variables and methods. So, at this stage, you should be comfortable with both of these concepts.

We will now start to look at some simple Object-Oriented principles and create our own class. The idea here will be to create a class called Cube that will include most of the Object-Oriented concepts that we have seen so far, such as member variables, methods, constructors, and destructors. We will also consider and apply access levels to variables, and we will use other useful structures such as arrays and loops to make our code more efficient.

So let’s get started:

First, from the Project view in Unity, create a new C# script and rename it Cube (i.e., Create | C#

This class will be used as a template to create objects of type

Open this script.

Replace the line

```
public class Cube : MonoBehaviour
```

with this line

```
public class Cube
```

This is because our new class will not extend the MonoBehaviour class.

Add the following lines of code at the beginning of the class (new code in bold).

```
public class Cube
{
private float speed;
private int color;
protected string name;
private float xPos, yPos, zPos;
}
```

In the previous code:

We declare several member variables: name along with three float variables that will be used for the coordinates of the cube.

Next, we will create a constructor for this class. As we have seen previously, the constructor will be used when an object of the class Cube is instantiated (for example, when a new cube is created).

Please add the following code within the class

```
public Cube()
{
speed = 1.0f;
color = 2;
name = "Cube";
xPos = yPos = zPos = 0.0f;
Debug.Log("I am a new cube and my name is" + name);
}
```

In the previous code:

We set the values of the member variables and we also set the values of the three float variables that will define the position of the cube. Lastly, we write the name of the new Cube object in the Console window.

So at this stage, we have defined the class. We have also defined member variables and methods, as well as a constructor for this class. The latter will make it possible to create new Cubes from other scripts. So now, we can start to create a new cube from the script called Game as follows:

Please save the code in the class called Cube. Open the script called Game. At this stage this script (the script should already be linked to an empty object called GameObject). For clarity, you can, if you wish, comment any of the code that is already present in the functions Start or Update. Add the following code to the Start function.

```
Debug.Log ("Creating a new cube");
Cube cube = new Cube ();
```

In the previous code:

We write the message "Creating a new cube" in the Console window. We also create a new cube by calling its constructor. You may notice the syntax:

```
className nameOfVariable = new className ();
```

You can now save your code and play the scene, and you should see the messages "Creating a new cube" and "I am a new cube and my name is Cube" in the Console window.

The reason for the second message is that by writing the following statement ...

```
Cube cube = new Cube ();
```

... we effectively call the default constructor from the class and we know that, amongst other things, this constructor will set and display the name of the new cube.

## Overloading our constructor

Now that we have created and instantiated a simple class, we will look at the concept of overloading. As you may recall, overloading a method means defining several methods with the same name but with different types of parameters; in our case, we will overload the constructor, so that, at instantiation time (that is, when we create a new object based on our class Cube), we have the choice to call different constructors, each of using different parameters to create a new object.

Overloading is part of the wider concept of polymorphism, where in our case, a method can take several (i.e., “poly”) shapes (i.e., “morph”).

Please add the following code to the class called Cube (i.e., just before the last curly bracket).

```
public Cube(int newColor)
{
    speed = 1.0f;
    color = newColor;

    name = "Cube";
    xPos = yPos = zPos = 0.0f;
    Debug.Log("I am a new cube and my name is" + name);
    Debug.Log("My Color Number is " + color);
}
```

In the previous code:

We define a new method called Cube that takes an integer parameter that will be referred as newColor within this method. The member variable color is set with the value of the parameter called newColor. As for the other Cube constructor, the member variables xPos, yPos, and zPos are set.

The last thing we need to do now is to modify the call to the constructor in the script called Game so that we instantiate a new Cube but using the constructor that we have just defined.

Please open the script called Game. Modify it as follows:

```
//Cube cube = new Cube ();
Cube cube2 = new Cube (2);
```

In the previous code:

We create a new cube called cube2. We call a constructor and pass the value 2. Because a constructor is called and that an int parameter is passed, then the second constructor (which takes one integer parameter) will be called accordingly.

As a result, the second constructor is called, and the value 2 should be used to define the color number for the new cube.

Once this is done, you can save both scripts and run the scene. You should see a message saying “I am a new cube and my name is Cube” followed by “My Color Number is 2” in the Console window.

## Using constant variables

In this section, we will be using constant variables; if you remember, constant variables have a constant value; in our case, this will be used to associate a color number to the name of a color so that it is easier to remember and use; so we will be doing the following:

- Define constant variables that will correspond to colors to be used for each of the new cubes.
- Associate each variable with a name.
- Use the constant variable when a cube is created to define its color.
- Display the color of the cube in the Console window.

So let's get started:

Please add the following code at the beginning of the class

```
public const int COLOR_BLUE = 0, COLOR_RED=1,
COLOR_YELLOW = 2, COLOR_GREEN = 3;
```

In the previous code:

We define four constant variables called COLOR_BLUE, COLOR_RED, COLOR_YELLOW, and COLOR_GREEN. Each of these colors is associated to a number, respectively 0, 1, 2, and 3. These variables are public which means that they can be accessed from anywhere.

Next, we will create a function that will display the color of our cube; along the way, we will also use a conditional statement.

Please add the following method to the class

```
public void displayColor()
{
    if (color == COLOR_BLUE)
    Debug.Log ("My Color is blue");
    else Debug.Log ("My color is not blue");
}
```

In the previous code:

We define a new method called displayColor. We check whether the color of the cube is blue (that its value is COLOR_BLUE). If this is the case, we then print the message "My Color is blue". Otherwise, we print the message "color is not blue".

At this stage we just need to modify the script called Game so that we can create a new cube based on a constant variable (for the color of the cube) and display this color also.

Please open the script called Game.

Add the following code to the Start function.

```
Cube cube3 = new Cube (Cube.COLOR_BLUE);
cube3.displayColor ();
```

In the previous code:

We create a new Cube variable called cube3. We call the second constructor, passing an integer variable; however, this time, we use a constant variable (as it is easier to remember) to define its color.
