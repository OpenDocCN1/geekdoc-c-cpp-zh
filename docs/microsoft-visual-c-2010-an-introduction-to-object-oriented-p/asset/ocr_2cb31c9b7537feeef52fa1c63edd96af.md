# # Decision-Making Issues in GUI Programs

Making a decision within a method in a GUI application is no different from making one in a console application; you can use if, if . . . else, and switch statements in the same ways. For example, Figure 4-23 shows a GUI Form that determines a movie patron discount as described in a program earlier in this chapter. Patrons who are under 12 or over 65 and are seeing a G-rated movie receive a discount, and any other combination pays full price. Figure 4-24 contains the Click() method that makes the discount determination based on age and rating after a user clicks the Determine Discount button. The Boolean expression tested in the if statement in this method is identical to the one in the console version of the program in Figure 4-15.

![](bbox=[0.06, 0.39, 0.53, 0.74])

Figure 4-23 The Movie Discount Form