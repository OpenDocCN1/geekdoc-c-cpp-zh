# Defining Naming Conventions

The goals of defining naming conventions are twofold:

+   - To make the code easy to read—If you define variables and function names sensibly, you should be able to virtually read code as you would an English sentence.

+   - To make identifier names easy to remember—If your identifiers are consistently formatted, remembering what you called a particular variable or function will be easier.

As you learned in the early chapters of this book, variable names should describe the data they contain. If you are storing somebody's surname, call it $surname. In general, strike a balance between length and readability. For example, storing the name in $n makes it easy to type, but the code is difficult to understand. Storing the name in $surname_of_the_current_user is more informative, but it's a lot to type (and therefore easier to make a typing error) and doesn't really add that much value.

Decide on capitalization. Variable names are case sensitive in PHP, as you learned earlier in this book. You need to decide whether your variable names will be all lowercase, all uppercase, or a mix—for example, capitalizing the first letter of words. One bad practice some programmers use is to have two variables with the same name but different capitalization just because they can, such as $name and $Name. I hope it is obvious to you by now why this practice is a terrible idea!

Function names have many of the same considerations as variable names, with a couple of extras. Function names should generally be verb oriented. Consider built-in PHP functions, such as addslashes() and mysqli_connect(), that describe what they are going to do or to with the parameters they are passed. This naming scheme greatly enhances code readability. Notice that these two functions have a different naming scheme for dealing with multiword function names. PHP's functions are inconsistent in this regard, partly as a result of having been written by a large group of people, but mostly because many function names have been adopted unchanged from various different languages and APIs.

Unlike variable names, function names are not case sensitive in PHP. You should probably stick to a particular format anyway when creating your own functions, just to avoid confusion within the code (or your organization).

Additionally, you might want to consider using the module-naming scheme used in many PHP modules—that is, prefixing the name of functions with the module name. For example, all the improved MySQL functions begin with mysqli_, and all the IMAP functions begin with imap_. If, for example, you have a shopping cart module in your code, you could prefix the function in that module with cart_.

In the end, the conventions and standards you use when writing code don't really matter, as long as you apply some consistent guidelines within your codebase and your team.