
calling function that wishes to handle this problem that it has occurred. If none of the calling functions handles the exception via a catch statement, the program will terminate.

- **128. Executable:** see executable program.

- **129. An executable program** is a program in a form suitable for running on a computer; it is composed of machine instructions along with data needed by those instructions.

- **130. The explicit keyword** tells the compiler not to call a specified constructor unless that constructor has been called explicitly. This prevents such a constructor from being called to perform an implicit conversion.

- **131. The keyword false** is a predefined value representing the result of a conditional expression whose condition is not satisfied. For example, in the conditional expression x < y, if x is not less than y, the result of the expression will be false.

- **132. A fencepost error** is a logical error that causes a loop to be executed one more or one fewer time than the correct count. A common cause of this error is confusing the number of elements in a vector or array with the index of the last element. The derivation of this term is by analogy with the problem of calculating the number of fence sections and fenceposts that you need for a given fence. For example, if you have to put up a fence 100 feet long and each section of the fence is 10 feet long, how many sections of fence do you need? Obviously, the answer is 10. Now, how many fenceposts do you need? 11. The confusion caused by counting fenceposts when you should be counting segments of fence (and vice versa) is the cause of a fencepost error. To return to a programming example, if you have a vector with 11 elements, the index of the last element is 10, not 11. Confusing the number of elements with the highest index has much the same effect as that of the fencepost problem. This sort of problem is also known, less colorfully, as an off-by-one error.

- **133. Field:** see manipulator.

- **134(a). A float** is a type of floating-point variable that can represent a range of positive and negative numbers, including fractional values. These numbers can vary from approximately 1.401298e-45 to approximately 3.40282e+38 (and 0), with approximately 6 digits of precision.

- **134(b). A floating-point variable** is a C++ approximation of a mathematical “real number”. Unlike mathematical real numbers, C++ floating-point variables have a limited range and precision depending on their types. See the individual types float and double for details.

- **135. A for statement** is a loop control statement that causes its controlled block to be executed while a specified logical expression (the continuation expression) is true. It also provides for a starting expression to be executed before the first execution of the controlled block and for a modification expression to be executed after every execution of the controlled block. For example, in the for statement for (i = 0; i < 10; i++), the initialization expression is i = 0, the continuation expression is i < 10, and the modification expression is i++.

- **136. A form-feed** character, when sent to a printer, causes the paper to be advanced to a new page.

- **137. The free store** is the area of memory where variables of the dynamic storage class store their data.

- **138. The keyword friend** allows access by a specified class or function to private or protected members of a particular class.

- **139. A function** is a section of code having a name, optional arguments, and a return type. The name makes it possible for one function to start execution of another one via a function call. The arguments provide input for the function, and the return type allows the function to provide output to its calling function when the return statement causes the calling function to resume execution.

- **140. A function call** (or call for short) causes execution to be transferred temporarily from the current function (the calling function) to the one named in the function call (the called function). Normally, when a called function is finished with its task, it returns to the calling function, which picks up execution at the statement after the function call.

- **141. A function declaration** tells the compiler some vital statistics of the function: its name, its arguments, and its return type. Before we can use a function, the compiler must have already seen its function declaration. The most common way to arrange for this is to use a #include statement to insert the function declaration from a header file into an implementation file.

- **142. Function header**; see function declaration.

- **143. Function overloading** is the C++ facility that allows us to create more than one function with the same name. So long as all such functions have different signatures, we can write as many of them as we wish and the compiler will be able to figure out which one we mean.

- **144. A general register** is a register whose usage is determined by the programmer, not predefined as with dedicated registers such as the stack pointer. On an Intel CPU such as the 486 or Pentium, the 16-bit general registers are ax, bx, cx, dx, si, di, and bp; the 32-bit general registers are eax, ebx, ecx, edx, esi, edi, and ebp.

- **145. A get pointer** holds the address of the next byte in the input area of an istream - that is, where the next byte will be retrieved if we use >> to read data from the stream.

- **146. Global scope** describes the visibility of variables defined outside any function; such variables can be accessed by code in any function. It also describes the visibility of functions defined outside any class.

- **147. The global namespace** is a name for the set of identifiers visible to all functions without a class or namespace name being specified. Adding identifiers to the global namespace should be avoided when possible, as such identifiers can conflict with other similar identifiers defined by other programmers.

- **148. A global function** is a function that has global scope.

- **149. A global variable** is a variable that has global scope.

- **150. Hardware** refers to the physical components of a computer - the ones you can touch. Examples include the keyboard, the monitor, and the printer.

- **151. A header file** is a file that contains class interface definitions and/or global function declarations. By convention, header files have the extension .h.

- **152. Hex** is a shortened form of hexadecimal.

- **153. A hexadecimal number system** has sixteen digits, '0' through '9' and 'a' through 'f'.

- **154. An identifier** is a user-defined name; both function names and variable names are identifiers. Identifiers must not conflict with keywords such as if and for; for example, you cannot create a function or a variable with the name **for**.

- **155. An if statement** is a statement that causes its **controlled block** to be executed if the logical expression specified in the **if statement** is true.

- **156. An ifstream** (pronounced “if stream”) is a **stream** used for input from a file.

- **157. Implementation**: see **class implementation**.

- **158. An implementation file** contains **source code statements** that are turned into **executable code** by a **compiler**. In this book, implementation files have the extension **.cpp**.

- **159. An implicit conversion** is one that occurs without the programmer’s explicit request. Also see **explicit**.

- **160. Include**: see **#include statement**.

- **161. An include guard** is a mechanism used to prevent the same class definition from being included in the same source code file more than once.

- **162. To increment** a variable means to add 1 to its value. This can be done in C++ by using the increment operator, **++**.

- **163. An index** is an expression used to select one of a number of elements of a **vector** or an **array**. It is enclosed in square brackets ([ ]). For example, in the expression a[i+1], the **index** is the expression i+1.

- **164. An index variable** is a variable used to hold an index into a **vector** or an **array**.

- **165. Inheritance** is the definition of one class as a more specific version of another previously defined class. The newly defined class is called the **derived** (or sometimes the **child**) class, while the previously defined class is called the **base** (or sometimes the **parent**) class. In this book, we use the terms **base** and **derived**. The derived class inherits all of the **member variables** and regular **member functions** from the base class. Inheritance is one of the primary organizing principles of **object-oriented programming**.

- **166. Initialization** is the process of setting the initial value of a **variable** or **const**. It is very similar to **assignment** but not identical. Initialization is done only when a variable or **const** is created, whereas a variable can be assigned to as many times as desired. A **const**, however, cannot be assigned to at all, so it must be initialized when it is created.

- **167. Input** is the process of reading data into the computer from the outside world. A very commonly used source of input for simple programs is the **keyboard**.

- **168. Instruction**: see **machine instruction**.

- **169. An int** (short for **integer**) is a type of **integer variable**. While the C++ language definition requires only that an int be at least as long as a short and no longer than a long, with most current C++ compilers this type is equivalent to either a short or a long, depending on the compiler you are using. A 16-bit compiler, such as Borland C++ 3.1, has 16-bit (2-byte) ints that are the same size as shorts.

- **170. An integer variable** is a C++ representation of a whole number. Unlike mathematical integers, C++ integers have a limited range, which varies depending on their types. See the individual types **char**, **short**, **int**, and **long** for details. The type **bool** is sometimes also considered an integer variable type.

- **171. Integral type**: see **integer variable**.
