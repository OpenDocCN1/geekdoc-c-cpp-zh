# Adding RadioButtons to a Form

Next you will add more Controls to the Bed and Breakfast Form. You generally use RadioButtons when a user must select from mutually exclusive options.

To add RadioButtons to the project:

+   1. Open the BedAndBreakfast project if it is not still open. In the Design view of the main Form, add a Button to the Form, using Figure 12-45 as a general guide to locations. Change the Button's Name property to mealButton and the Button's Text to Click for meal options.

![](bbox=[0.36, 0.31, 0.75, 0.6])

Figure 12-45 BedAndBreakfast Form with an added Button

+   2. From the main menu, select Project, click Add New Item, and click Windows Form. Name the Form BreakfastOptionForm and click Add. On the new Form, make the following changes:

+   • Set the Form's BackColor to Yellow.

+   • Drag a Label onto the Form. Name it appropriately and set its Text to Select your breakfast option.

+   • Drag three RadioButtons onto the Form. Set their respective Text properties to Continental, Full, and Deluxe. Set their respective Names to contButton, fullButton, and deluxeButton.

+   • Drag a Label onto the Form, then set its Text to Price: and its Name to priceLabel. Make the Font property a little larger than for the other Form components.