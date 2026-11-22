You can find the completed project at the website in the Example 5F folder, which is in the Chapter 5 folder.

# Thinking about Extensibility and Enhanceability

Although making the changes you just made does make it easier to add new countries (all you need to do is declare another budget for New Zealand, for example, and call the spendDollars and chargeForeignCurrency functions as needed), this approach is fraught with danger.

For example, one problem with this kind of module design is that the data itself is accessible to all functions, and an errant function could think it was updating vacationBudgetEngland. Because of a typing or copy-and-paste error (easily done on my part), it could end up updating vacationBudget Europe instead.

Perhaps you think that this is one of those theoretical issues that won't usually happen if you're doing your job right. Well, when I was doing the code for this example, I actually did that — I typed vacationBudgetEurope when I meant to type vacationBudgetEngland.

But more important, if you ever want to change the struct, you have to go out and find all the functions that used it and change them. For example, what if I decided I wanted to change the budget member so that it continued to hold the starting budget, and I wanted to add a new variable whatsLeft to let me know what my remaining balance was? In this program, that's not a problem because I only have to change two functions. But in a more complex program, I could have functions all over the place that are using budget that I would have to find and change.

In addition, this program is not very extensible. If you wanted to have a different kind of budget for New Zealand, for example, one where you tracked your wool purchases, you would either have to add that to all the countries you visited (even though you didn't use it anywhere except New Zealand) or you would have to create a special struct for New Zealand and rewrite the spendDollars and spendForeignCurrency functions to use the new struct. If you then needed to go back to make a change to the original struct for any reason, you would have to remember to change both structs and all the functions that used them.