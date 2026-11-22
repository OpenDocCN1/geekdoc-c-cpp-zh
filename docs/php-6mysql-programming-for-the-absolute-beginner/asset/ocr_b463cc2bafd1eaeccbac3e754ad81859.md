You may be surprised that I even put an else clause in this code. Since you know the value of $roll must be between 1 and 6 and you checked each of those values, the program should never need to evaluate the else clause. Things in programming don't always work out the way you expect, so it's a great idea to have some code in an else clause even if you don't expect to ever need it. It's much better to get a message from your program explaining that something unexpected occurred than to have your program blow up inexplicably while your users are using it.

The indentation for a multiple-condition if statement is useful so you can tell which parts of the code are part of the if structure, and which parts are meant to be executed if a particular condition turns out to be true.

# USING THE SWITCH STRUCTURE TO SIMPLIFY PROGRAMMING

The situation in the Binary Dice program happens often enough that another structure is designed for when you are comparing one variable to a number of possible values. The Switch Dice program in Figure 3.9 looks identical to the Binary Dice program as far as the user is concerned, except Switch Dice shows the roll's Roman numeral representation.

![](bbox=[0.26, 0.52, 0.88, 0.87])

FIGURE 3.9 This version shows the die roll in Roman numerals.

While the outward appearance of the last two programs is extremely similar, the underlying code is changed to illustrate a very handy device called the switch structure. This device begins