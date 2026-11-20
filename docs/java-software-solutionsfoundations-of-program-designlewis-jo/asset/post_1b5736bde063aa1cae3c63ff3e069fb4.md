
- PP 8.7 The programming projects of Chapter 4 discussed a Card class that represents a standard playing card. Create a class called DeckOfCards that stores 52 objects of the Card class. Include methods to shuffle the deck, deal a card, and report the number of cards left in the deck. The shuffle method should assume a full deck. Create a driver class with a main method that deals each card from a shuffled deck, printing each card as it is dealt.

- PP 8.8 Design and implement an application that reads a sequence of up to 25 pairs of names and postal (ZIP) codes for individuals. Store the data in an object designed to store a first name (string), last name (string), and postal code (integer). Assume each line of input will contain two strings followed by an integer value, each separated by a tab character. Then, after the input has been read in, print the list in an appropriate format to the screen.

- PP 8.9 Modify the program you created in PP 8.8 to accomplish the following:
  - Support the storing of additional user information: street address (string), city (string), state (string), and 10 digit phone number (long integer, contains area code and does not include special characters such as '(', ')', or '-')
  - Store the data in an ArrayList object.

- PP 8.10 Use the Question class from Chapter 7 to define a Quiz class. A quiz can be composed of up to 25 questions. Define the add method of the Quiz class to add a question to a quiz. Define the giveQuiz method of the Quiz class to present each question in turn to the user, accept an answer for each one, and keep track of the results. Define a class called QuizTime with a main method that populates a quiz, presents it, and prints the final results.

- PP 8.11 Modify your answer to PP 8.10 so that the complexity level of the questions given in the quiz is taken into account. Overload the giveQuiz method so that it accepts two integer parameters that specify the minimum and maximum complexity levels for the quiz questions and presents only questions in that complexity range. Modify the main method to demonstrate this feature.

- PP 8.12 Design a class that represents a star with a specified radius and color. Use a filled polygon to draw the star. Design and implement a program that draws 10 stars of random radius in random locations.

- PP 8.13 Design a class that represents the visual representation of a car. Use polylines and polygons to draw the car in any graphics context and at any location. Create a main driver to display the car.

- PP 8.14 Modify the solution to PP 8.13 so that it uses the Polygon class to represent all polygons used in the drawing.

- PP 8.15 Modify the QuoteOptions program from Chapter 5 so that it provides three additional quote options. Use an array to store all of the quote strings.

- PP 8.16 Design and implement a program that draws 20 circles, with the radius and location of each circle determined at random. If a circle does not overlap any other circle, draw that circle in black. If a circle overlaps one or more other circles, draw it in cyan. Use an array to store a representation of each circle, then determine the color of each circle. Two circles overlap if the distance between their center points is less than the sum of their radii.

- PP 8.17 Design and implement a program that draws a checkerboard with five red and eight black checkers on it in various locations. Store the checkerboard as a two-dimensional array.

- PP 8.18 Modify the program from PP 8.17 so that the program determines whether any black checkers can jump any red checkers. Under the checkerboard, print (using drawString) the row and column position of all black checkers that have possible jumps.

- PP 8.19 Modify the RubberLines program from this chapter so that it shows all of the lines drawn. Show only the final lines (from initial mouse press to mouse release), not the intermediate lines drawn to show the rubberbanding effect. Hint: Keep track of a list of objects that represents the lines similar to how the Dots program kept track of multiple dots.

- PP 8.20 Design and implement a program that counts the number of times the mouse has been clicked. Display that number in the center of the applet window.

- PP 8.21 Design and implement an application that creates a polyline shape dynamically using mouse clicks. Each mouse click adds a new line segment from the previous point. Include a button below the drawing area to clear the current polyline and begin another.

- PP 8.22 Design and implement an application that draws a circle using a rubberbanding technique. The circle size is determined by a mouse drag. Use the original mouse click location as a fixed center point. Compute the distance between the current location of the mouse pointer and the center point to determine the current radius of the circle.

- PP 8.23 Design and implement an application that serves as a mouse odometer, continually displaying how far, in pixels, the mouse has moved (while it is over the program window). Display the current odometer value using a label. Hint: Use the mouse movement event to determine the current position, and compare it to the last position of the mouse. Use the distance formula to see how far the mouse has traveled, and add that to a running total distance.

- PP 8.24 Design and implement a program whose background changes color depending on where the mouse pointer is located. If the mouse pointer is on the left half of the program window, display red; if it is on the right half, display green.

- PP 8.25 Design and implement a class that represents a spaceship, which can be drawn (side view) in any particular location. Create a program that displays the spaceship so that it follows the movement of the mouse. When the mouse button is pressed down, have a laser beam shoot out of the front of the spaceship (one continuous beam, not a moving projectile) until the mouse button is released.

- PP 8.26 Design and implement a program that helps a hospital analyze the flow of patients through the emergency room. A text input file contains integers that represent the number of patients that entered the emergency room during each hour of each day for four weeks. Read the information and store it in a three dimensional array. Then analyze it to compare the total number of patients per week, per day, and per hour. Display the results of the analysis.

- PP 8.27 Modify the Direction program from this chapter so that the image is not allowed to move out of the visible area of the panel. Ignore any key event that would cause that to happen.

- PP 8.28 Modify the Direction program from this chapter so that, in addition to responding to the arrow keys, it also responds to four other keys that move the image in diagonal directions. When the 't' key is pressed, move the image up and to the left. Likewise, use 'u' to move up and right, 'g' to move down and left, and 'j' to move down and right. Do not move the image if it has reached a window boundary.

## LA Air Traffic Control

## What Happened?

At about 5 pm on Tuesday, September 14, 2004, the Los Angeles air traffic control center suddenly lost voice contact with 400 planes they were tracking in the southwestern United States. The Voice Switching and Control System (VSCS), designed by the Harris Corp. of Melbourne, Florida, had unexpectedly shut down. Then the backup system designed to take over when such a failure occurred crashed within a minute after it was activated. Without the controller's guidance, planes began coming dangerously close to each other, resulting in several near misses.

![](img/1efaab5d34a978460f04ec9facb45c1a_465_0.png)

Air traffic controllers in action, using voice and imaging systems.

Collisions were avoided due in part to the quick thinking of some controllers, who used their cell phones to alert other traffic-control centers and the airlines. But the main reason the incident wasn't a disaster was the on-board collision avoidance systems now found in commercial jets. These systems track the transponders of nearby aircraft and give emergency instructions to the pilots to climb or descend at the last minute. It's likely that several midair collisions would have resulted if the problem had occurred 10 to 15 years earlier, before planes had such avoidance systems.

## What Caused It?

Officially, the incident was blamed on human error. The FAA reported that the problem was “not the result of system reliability” and would have been avoided if FAA procedures had been followed. The key procedure in this case requires that the voice switching system be rebooted every 30 days.

The root cause, however, was traced to a software problem. The VSCS relies on a subsystem that periodically runs built-in tests. A countdown timer in the subsystem is used to determine when the tests will run. The timer counts down in milliseconds, starting at the highest numeric value that the system could handle: 2^32. That's just over four billion milliseconds. It takes just under 50 days for the timer to go from 2^32 down to zero. Unfortunately, when the timer reaches zero, the tests cannot be run, and the system shuts down. By rebooting the system every 30 days, the timer is reset almost three weeks before it expires.
