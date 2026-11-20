We then create a switch structure whereby, depending on the value of the variable the program will switch to the relevant section (i.e., the portion of code starting with case case etc.). Note that in our code, we look for the values 2 or However, if the variable choice is not equal to 1 or 2 or 3, the program will go to the section called This is because this section is executed if all of the other possible choices (i.e., 1, 2, or 3) have not been fulfilled (or selected).

Note that each choice or branch starts with the keyword case and ends with the keyword The break keyword is there to specify that after executing the commands included in the branch (or the current choice), the program should exit the switch structure. Without any break statement we will remain in the switch structure and the next line of code will be executed.

So let's consider the previous example and see how this would work in practice. In our case, the variable choice is set to so we will enter the switch structure, and then look for the section that deals with a value of 1 for the variable This will be the section that starts with case then the command print ("you chose 1"); will be executed, followed by the command indicating that we should exit the switch structure; finally the command print ("We have exited the switch structure") will be executed.

Switch structures are very useful to structure your code and when dealing with mutually exclusive choices (i.e., only one of the choices can be processed) based on an integer value, especially in the case of menus. In addition, switch structures make for cleaner and easily understandable code.

# Loops

There are times when you have to perform repetitive tasks as a programmer; many times, these can be fast forwarded using loops which are structures that will perform the same actions repetitively based on a condition. So, the process is usually as follows when using loops: