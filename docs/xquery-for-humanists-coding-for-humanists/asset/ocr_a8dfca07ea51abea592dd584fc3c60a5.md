Before we use the function in a concrete example, let's break down this function signature into its parts and make sure we understand the notation.

The initial part, fn:contains(), provides the qualified name of the function. We learned about qualified names above in our discussion of fn:string().

Next comes a set of parentheses. Inside the parentheses, the function's required arguments are listed along with their data types. In this case, we see that the function takes two arguments, and each must be a string; the xs: prefix of xs:string signals to the XQuery processor that the argument must be the precise kind of string defined in the XML Schema Datatypes specification. (Note that the variable names here, arg1 and arg2, are conventional generic names for variables in function signatures; the variable names in function signatures are sometimes less generic but are ultimately arbitrary. A variable's name should mnemonically suggest what information it contains.)

Next, notice the question marks that follow the type declarations, such as in xs:string?; these question marks are quantifiers. The question mark indicates that you can pass in either zero strings or one string. Note that the “zero” possibility doesn't mean that you can omit the argument entirely when calling the function—if you don't have a string to send, you'll need to provide the function with an empty sequence, represented by an empty set of parentheses (()), instead.

Finally, on the right side of the parentheses is the function's return type. This indicates what type of information you'll receive from the function. In this case, the signature shows that we'll receive a boolean value—either true() or false()—in response.

To rephrase the function signature in plainer English, the fn:contains() function takes two arguments, each a string, and it returns a single boolean value: true() or false().

Whew! There's a lot of information packed into function signatures. You'll want to get accustomed to reading function signatures since they're essential to understanding what a function does and how to use it. For now, let's practice with fn:contains().