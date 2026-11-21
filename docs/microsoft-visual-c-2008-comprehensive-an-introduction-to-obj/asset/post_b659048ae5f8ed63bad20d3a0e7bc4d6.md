
- 6. To combine two delegates using the + operator, the `delegate` objects must _______.
  a. have the same parameter list
  b. have the same return type
  c. both of these
  d. neither of these

- 7. In C#, a(n) _______ occurs when something interesting happens to an object.
  a. delegate
  b. event
  c. notification
  d. instantiation

- 8. In C#, an event provides a way for a class to allow clients to provide _______.
  a. GUI objects that other classes can use
  b. delegates to methods
  c. arguments to other classes
  d. widgets to Forms

- 9. An event handler `delegate` requires _______ arguments.
  a. zero
  b. one
  c. two
  d. any number greater than zero

- 10. Using an event handler, the sender is the _______.
  a. delegate associated with the event
  b. method called by the event
  c. object where the event was initiated
  d. class containing the method that the event invokes

- 11. The `EventArgs` class contains a static field named _______.
  a. Empty
  b. Text
  c. Location
  d. Source

- 12. When creating events, you can use a predefined delegate type named _______ that is automatically provided by the .NET Framework.
  a. EventArgs
  b. EventHandler
  c. EventType
  d. Event

- 13. Which of the following is not a predefined Control event?
  a. MouseEnter
  b. Click
  c. Destroy
  d. TextChanged

- 14. A single Control can raise ______ event(s).
  a. one
  b. two
  c. five
  d. any number of

- 15. When you create Forms with Controls that raise events, an advantage to creating the code by hand over using the Visual Studio IDE is ______ .
  a. you are less likely to make typing errors
  b. you save a lot of repetitive typing
  c. you are less likely to forget to set a property
  d. you gain a clearer understanding of the C# language

- 16. When a Form contains three Controls and one has focus, you can raise an event by ______ .
  a. clicking any Control
  b. pressing Enter
  c. either of these
  d. none of these

- 17. The TabStop property of a Control is a(n) ______ .
  a. integer value indicating the tab order
  b. Boolean value indicating whether the Control has a position in the tab sequence
  c. string value indicating the name of the method executed when the Control raises an event
  d. delegate name indicating the event raised when the user tabs to the Control

- 18. The TabIndex property of a Control is a(n) ______ .
  a. integer value indicating the tab order
  b. Boolean value indicating whether the Control has a position in the tab sequence
  c. string value indicating the name of the method executed when the Control raises an event
  d. delegate name indicating the event raised when the user tabs to the Control

- 19. The Control that causes an event is the ______ argument to an event method.
  a. first
  b. second
  c. third
  d. fourth

- 20. Which of the following is true?
  a. You can generate a single event from multiple Controls.
  b. You can generate multiple events from a single Control.
  c. Both of the above are true.
  d. None of the above are true.

## EXERCISES

- 1. Create a Form that contains three Labels that hold famous quotes of your choice. When the program starts, the background color of the Form and each Label should be black. When the user passes a mouse over a Label, change its BackColor to white, revealing the text of the quote. Save the project as **DisplayQuotes**.

- 2. Create a Form with a list of three LinkLabels that link to any three Web sites you choose. When a user clicks a LinkLabel, link to that site. When a user’s mouse hovers over a LinkLabel, display a brief message that explains the site’s purpose. After a user clicks a link, move the most recently selected link to the top of the list and move the other two links down, making sure to retain the correct explanation with each link. Save the project as **RecentlyVisitedSites**.

- 3. Create a Form with a ListBox that lists at least four sports teams of your choice. When the user places the mouse over the ListBox, display a Label that contains single-game ticket prices for each team. The Label disappears when the user’s mouse leaves the ListBox area. When the user clicks a team name in the ListBox, display another Label that contains the correct ticket price. Also change the BackColor of the Form to the selected team’s color. Save the project as **TeamSelector**.

- 4. Locate an animated .gif file on the Web or use the one stored in the Chapter12 folder on your Student Disk. Create a Form that contains a PictureBox. Display three different messages on a Label—one when the user’s mouse is over the PictureBox, one when the mouse is not over the PictureBox, and one when the user clicks the PictureBox. Save the project as **Animated**.

- 5. The Sunshine Subdivision allows users to select siding for their new homes, but they allow only specific trim colors with each siding color. Create a Form for Sunshine Subdivision that allows a user to choose one of three siding colors from a ListBox—white, gray, or blue. When the user selects a siding color, the program should display a second ListBox that contains only the following choices:
  - White siding–black, red, green, or dark blue trim
  - Gray siding–black or white trim
  - Blue siding–white or dark blue trim

  After the user selects a trim color, the program should display a congratulatory message on a Label indicating that the choice is a good one. The trim ListBox also becomes invisible. If the user makes a new selection from the siding ListBox, the congratulatory message is invisible until the user selects a complementary trim.

  Hint: You can remove the entire contents of a ListBox using the Items.Clear() method, as in this.listBox2.Items.Clear();.
  Save the project as **SunshineSubdivision**.

- 6. Create a Form that contains a guessing game with five RadioButtons numbered 1 through 5. Randomly choose one of the RadioButtons as the winning button. When the user clicks a RadioButton, display a message indicating whether the user is right.

  Add a Label to the Form that provides a hint. When the user's mouse hovers over the label, notify the user of one RadioButton that is incorrect. After the user makes a selection, disable all the RadioButtons. Save the project as GuessANumber.

  > NOTE You can create a random number that is at least min but less than max using the following statements:
  > 
  > ```
  > Random RandomClass = new Random();
  > int randomNumber;
  > randomNumber = RandomClass.Next(min, max);
  > ```

- 7. Create a Form that contains two randomly generated arrays, each containing 100 numbers. Include two Buttons labeled “1” and “2”. Starting with position 0 in each array, ask the user to guess which of the two arrays contains the higher number and to click one of the two buttons to indicate the guess. After each button click, the program displays the values of the two compared numbers, as well as running counts of the number of correct and incorrect guesses. After the user makes a guess, disable the Buttons while the user views the results. After clicking a Next button, the user can make another guess using the next two array values. If the user makes more than 100 guesses, the program should reset the array subscript to 0 so the comparisons start over, but continue to keep a running score. Save the project as PickLarger.

## DEBUGGING EXERCISES

> NOTE Immediately save the two project folders with their new names before starting to correct their errors.

Each of the following files or projects in the Chapter 12 folder on your Student Disk has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file or project using the same filename preceded with Fixed. For example, the file DebugTwelve1.cs will become FixedDebugTwelve1.cs and the project folder for DebugTwelve3 will become FixedDebugTwelve3.

- a. DebugTwelve1.cs
- b. DebugTwelve2.cs
- c. DebugTwelve3.cs
- d. DebugTwelve4.cs

## UP FOR DISCUSSION

- 1. Programming is a job that can be done from a remote location. For example, as a professional programmer, you might be able to work from home. Does this appeal to you? What are the advantages and disadvantages? If you have other programmers working for you, would you allow them to work from home? Would you require any “face time”—that is, time in the office with you or other workers?

- 2. Programming is a job that can be done from a remote location. For example, your organization might contact programmers who live in another country where wages are considerably lower than in the United States. Do you have any objections to employers using these workers? If so, what are they? If not, what objections might others have?

- 3. Suppose your organization hires programmers to work in another country. Suppose you also discover that working conditions there are not the same as in your country. For example, the buildings in which the workers do their jobs might not be subject to the same standards for ventilation and fire codes as the building where you work. Is your company under any obligation to change the working conditions?

- 4. Would you ever participate in a computer dating site? Would you go on a date with someone you met over the Web? What precautions would you take before such a date?
